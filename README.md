# Multi-agent-automation-work-flow-for-invoice-processing

Create a multi-agent automation workflow for processing both PO and Non-PO invoices:
Agent 1 (Intake & Validation Agent): Extracts data from the invoice image and stores it in a Pandas DataFrame and CSV format. It checks for and identifies currency mismatches, country mismatches, insufficient PO balances, unusually high invoice amounts, country tax mismatches, and duplicate invoices (checking for the same invoice across both PO and Non-PO records). It also prioritizes processing based on the invoice date—for example, if an invoice is dated today, it is processed today as high priority. If the invoice is invalid or a duplicate, it flags it accordingly. If information or validation is missing, it routes the invoice to the Procurement Agent team (or the Tax Agent team for tax-specific issues).
Agent 2 (Procurement Agent): Identifies missing information and supplies the required details back to Agent 1. If vendor authentication is needed, it contacts the vendor directly; if the vendor does not exist in the system, it routes the request to the Vendor Creation Agent team.
Agent 3 (Vendor Creation Agent): Provides the required vendor information or, when creating a new vendor, sends an authorization request to the vendor to collect required onboarding documents and details. Once created, it sends the vendor details back to the Procurement Agent, which forwards them to Agent 1, and Agent 1 routes the validated invoice to the Payment Agent team. If Agent 1 finds no issues initially, it sends the invoice directly to the Payment Agent to process upon the invoice's maturity date.
Agent 4 (Payment Agent): Processes scheduled payments. If any payment issues arise—such as a direct payment requirement or an uncreated vendor—it routes the invoice to the R2R (Record-to-Report) Agent team.
Agent 5 (R2R Agent): Handles payment exceptions, direct payments, and invoices where standard vendor creation was bypassed.
Agent 6 (Tax Agent): Resolves tax-related issues, including missing tax, incorrect tax calculations, and country-based tax mismatches, and sends the corrected data back to Agent 1 or Agent 2.
Cross-Workflow Notification Rule: Across all agents in the workflow, if a high-priority invoice encounters any issue, an acknowledgment is automatically sent to the vendor via the help desk or email."


from datetime import datetime, timedelta
import hashlib
import os
from typing import Any, Dict, List
import pandas as pd

CSV_PATH = "invoices_master_2026.csv"

# Reference Master Rules
COUNTRY_CURRENCY_MAP = {"IN": "INR", "US": "USD", "DE": "EUR", "GB": "GBP"}
COUNTRY_TAX_RATES = {
    "IN": 0.18,
    "US": 0.00,
    "DE": 0.19,
    "GB": 0.20,
}  # Standard rates
HUGE_AMOUNT_THRESHOLD = 100000.00


class InvoiceState:

    def __init__(self, image_path: str):
        self.image_path = image_path
        self.data: Dict[str, Any] = {}
        self.priority: str = "NORMAL"
        self.issues: List[str] = []
        self.status: str = "NEW"
        self.is_direct_pay: bool = False
        self.vendor_acknowledged: bool = False


# =========================================================
# GLOBAL HOOK: High-Priority Vendor Email / Help Desk Alert
# =========================================================
def trigger_high_priority_acknowledgment(state: InvoiceState, agent_name: str):
    """If a HIGH priority invoice encounters an issue in ANY agent,

    acknowledge the vendor immediately via Help Desk & Email.
    """
    if state.priority == "HIGH" and state.issues:
        latest_issue = state.issues[-1]
        inv_no = state.data.get("invoice_number", "UNKNOWN")
        vendor_email = state.data.get("vendor_email", "vendor@example.com")
        print(
            f"  [HELP DESK & EMAIL ALERT | {agent_name}] High-Priority Invoice {inv_no} "
            f"has an issue ('{latest_issue}'). Sending immediate acknowledgment to {vendor_email}."
        )
        state.vendor_acknowledged = True


# =========================================================
# AGENT 1: Intake, Extraction, Priority & Validation Agent
# =========================================================
class IntakeValidationAgent:

    def __init__(self, po_db: Dict[str, float], csv_path: str = CSV_PATH):
        self.po_db = po_db  # {po_number: available_balance}
        self.csv_path = csv_path

    def extract_from_image(self, image_path: str) -> Dict[str, Any]:
        # Simulated VLM/OCR extraction payload
        today_str = datetime.now().strftime("%Y-%m-%d")
        return {
            "invoice_number": "INV-90045",
            "vendor_name": "Apex Global Tech",
            "vendor_email": "billing@apexglobal.example.com",
            "vendor_id": None,  # Missing -> needs Procurement / Vendor Creation
            "po_number": "PO-5001",  # Present -> PO Invoice (None -> NON_PO)
            "invoice_date": (
                today_str
            ),  # Today's date -> triggers HIGH priority same-day processing
            "payment_terms_days": 0,  # Due immediately
            "country": "IN",
            "currency": (
                "USD"
            ),  # Mismatch! Expected INR for IN -> flags currency mismatch
            "subtotal": 120000.00,  # Exceeds HUGE_AMOUNT_THRESHOLD
            "tax_amount": 10000.00,  # Mismatch! Expected 18% of 120,000 = 21,600 -> flags Tax Agent
            "total_amount": 130000.00,
            "is_valid_document": True,
        }

    def persist_to_dataframe_and_csv(self, state: InvoiceState) -> pd.DataFrame:
        record = {
            **state.data,
            "priority": state.priority,
            "status": state.status,
            "issues": "; ".join(state.issues),
        }
        df_new = pd.DataFrame([record])
        if os.path.exists(self.csv_path):
            df_old = pd.read_csv(self.csv_path)
            df_all = pd.concat([df_old, df_new], ignore_index=True)
            df_all.drop_duplicates(
                subset=["cross_type_dup_key"], keep="last", inplace=True
            )
        else:
            df_all = df_new
        df_all.to_csv(self.csv_path, index=False)
        return df_all

    def _is_cross_type_duplicate(self, dup_key: str) -> bool:
        """Checks duplicates across BOTH PO and NON-PO invoices in CSV."""
        if not os.path.exists(self.csv_path):
            return False
        df = pd.read_csv(self.csv_path)
        return dup_key in set(df["cross_type_dup_key"].dropna().tolist())

    def run(self, state: InvoiceState, recheck: bool = False) -> str:
        if not recheck:
            state.data = self.extract_from_image(state.image_path)

        d = state.data
        state.issues.clear()

        # 1. Classify PO vs NON-PO
        d["invoice_type"] = "PO" if d.get("po_number") else "NON_PO"

        # 2. Invoice Date Priority Check (Today's date = HIGH priority, process today)
        today_str = datetime.now().strftime("%Y-%m-%d")
        if d.get("invoice_date") == today_str:
            state.priority = "HIGH"
        else:
            state.priority = "NORMAL"

        # 3. Cross-Type Duplicate Key (Checks same invoice across PO & Non-PO)
        raw_dup = f"{d.get('vendor_name')}_{d.get('invoice_number')}_{d.get('subtotal')}"
        dup_key = hashlib.sha256(raw_dup.encode()).hexdigest()[:16]
        d["cross_type_dup_key"] = dup_key

        if not d.get("is_valid_document") or d.get("total_amount", 0) <= 0:
            state.status = "INVALID_INVOICE"
            state.issues.append("Corrupt or zero-value invoice")
            trigger_high_priority_acknowledgment(state, "Agent 1 (Intake)")
            self.persist_to_dataframe_and_csv(state)
            return "END_INVALID"

        if not recheck and self._is_cross_type_duplicate(dup_key):
            state.status = "DUPLICATE_INVOICE"
            state.issues.append(
                "Duplicate invoice detected across PO/Non-PO records"
            )
            trigger_high_priority_acknowledgment(state, "Agent 1 (Intake)")
            self.persist_to_dataframe_and_csv(state)
            return "END_DUPLICATE"

        # 4. Run Domain Validations
        tax_issue = False
        procurement_issue = False

        # A. Country & Currency Mismatch
        country = d.get("country")
        expected_curr = COUNTRY_CURRENCY_MAP.get(country)
        if not expected_curr:
            state.issues.append(f"Country mismatch/unsupported: {country}")
            procurement_issue = True
        elif d.get("currency") != expected_curr:
            state.issues.append(
                f"Currency mismatch: got {d.get('currency')}, expected {expected_curr} for {country}"
            )
            procurement_issue = True

        # B. PO Balance & Huge Amount Checks
        if d["invoice_type"] == "PO":
            po_bal = self.po_db.get(d["po_number"], 0.0)
            if d["total_amount"] > po_bal:
                state.issues.append(
                    f"PO amount insufficient: invoice {d['total_amount']} > PO balance {po_bal}"
                )
                procurement_issue = True

        if d["total_amount"] > HUGE_AMOUNT_THRESHOLD:
            state.issues.append(
                f"Huge amount alert ({d['total_amount']}): requires Procurement/Finance sign-off"
            )
            procurement_issue = True

        # C. Country Tax Validation
        expected_rate = COUNTRY_TAX_RATES.get(country, 0.0)
        expected_tax = round(d["subtotal"] * expected_rate, 2)
        if d.get("tax_amount") is None:
            state.issues.append("Tax missing on invoice")
            tax_issue = True
        elif abs(d["tax_amount"] - expected_tax) > 0.01:
            state.issues.append(
                f"Country tax mismatch ({country}): got {d['tax_amount']}, expected {expected_tax}"
            )
            tax_issue = True

        # D. Missing Vendor ID
        if not d.get("vendor_id"):
            state.issues.append("Missing Vendor ID / Vendor not onboarded")
            procurement_issue = True

        # Trigger High-Priority Acknowledgment if any issue found
        if state.issues:
            trigger_high_priority_acknowledgment(state, "Agent 1 (Intake)")
            state.status = "EXCEPTION_ROUTING"
            self.persist_to_dataframe_and_csv(state)
            # Route Tax issues first to Tax Agent, otherwise Procurement Agent
            if tax_issue:
                return "ROUTE_TO_TAX"
            if procurement_issue:
                return "ROUTE_TO_PROCUREMENT"

        state.status = "READY_FOR_PAYMENT"
        self.persist_to_dataframe_and_csv(state)
        return "ROUTE_TO_PAYMENT"


# =========================================================
# AGENT 6: Tax Compliance & Resolution Agent
# =========================================================
class TaxAgent:

    def run(self, state: InvoiceState) -> str:
        d = state.data
        country = d.get("country", "IN")
        rate = COUNTRY_TAX_RATES.get(country, 0.0)

        # Recalculate and fix tax mismatch
        corrected_tax = round(d["subtotal"] * rate, 2)
        print(
            f"[Agent 6 - Tax] Correcting {country} tax from {d.get('tax_amount')} -> {corrected_tax}"
        )
        d["tax_amount"] = corrected_tax
        d["total_amount"] = round(d["subtotal"] + corrected_tax, 2)
        d["tax_verified"] = True

        # If vendor/PO issues still remain, route to Procurement; else back to Agent 1
        if not d.get("vendor_id") or d.get("currency") != COUNTRY_CURRENCY_MAP.get(
            country
        ):
            return "ROUTE_TO_PROCUREMENT"
        return "RETURN_TO_AGENT_1"


# =========================================================
# AGENT 2: Procurement Enrichment & Vendor Auth Agent
# =========================================================
class ProcurementAgent:

    def __init__(self, vendor_db: Dict[str, str], po_db: Dict[str, float]):
        self.vendor_db = vendor_db
        self.po_db = po_db

    def run(self, state: InvoiceState) -> str:
        d = state.data
        country = d.get("country", "IN")

        # 1. Resolve Currency / Country Mismatch
        expected_curr = COUNTRY_CURRENCY_MAP.get(country, "INR")
        if d.get("currency") != expected_curr:
            print(
                f"[Agent 2 - Procurement] Aligning currency {d.get('currency')} -> {expected_curr}"
            )
            d["currency"] = expected_curr

        # 2. Resolve Insufficient PO Balance & Huge Amount Approval
        if d["invoice_type"] == "PO":
            po_num = d["po_number"]
            if d["total_amount"] > self.po_db.get(po_num, 0.0):
                print(
                    f"[Agent 2 - Procurement] Raising PO amendment for {po_num} to cover {d['total_amount']}"
                )
                self.po_db[po_num] = d["total_amount"] + 10000.0

        # 3. Check if Vendor Exists
        vendor_name = d.get("vendor_name")
        if vendor_name not in self.vendor_db:
            state.issues.append(f"Vendor '{vendor_name}' not found in ERP")
            trigger_high_priority_acknowledgment(state, "Agent 2 (Procurement)")
            return "ROUTE_TO_VENDOR_CREATION"

        # Vendor exists -> request authentication if needed and return to Agent 1
        d["vendor_id"] = self.vendor_db[vendor_name]
        d["vendor_authenticated"] = True
        print(
            f"[Agent 2 - Procurement] Enrichment complete. Returning to Agent 1."
        )
        return "RETURN_TO_AGENT_1"


# =========================================================
# AGENT 3: Vendor Creation & Onboarding Agent
# =========================================================
class VendorCreationAgent:

    def __init__(self, vendor_db: Dict[str, str]):
        self.vendor_db = vendor_db

    def run(self, state: InvoiceState, onboarding_completed: bool = True) -> str:
        vendor_name = state.data.get("vendor_name")
        print(
            f"[Agent 3 - Vendor Creation] Sending authorization & KYC doc request to {vendor_name}..."
        )

        if onboarding_completed:
            new_id = f"VND-{abs(hash(vendor_name)) % 10000:04d}"
            self.vendor_db[vendor_name] = new_id
            state.data["vendor_id"] = new_id
            print(
                f"[Agent 3 - Vendor Creation] Created {new_id}. Sending back to Procurement Agent."
            )
            return "RETURN_TO_PROCUREMENT"
        else:
            # Cannot wait for vendor creation on urgent invoice -> flag Direct Pay for R2R
            state.is_direct_pay = True
            state.issues.append(
                "Vendor onboarding pending; escalated for R2R Direct Pay"
            )
            trigger_high_priority_acknowledgment(
                state, "Agent 3 (Vendor Creation)"
            )
            return "RETURN_TO_PROCUREMENT"


# =========================================================
# AGENT 4: Payment Processing Agent
# =========================================================
class PaymentAgent:

    def run(self, state: InvoiceState) -> str:
        d = state.data

        # Route to R2R if Direct Pay or Vendor still uncreated
        if state.is_direct_pay or not d.get("vendor_id"):
            state.issues.append("Direct payment / uncreated vendor exception")
            trigger_high_priority_acknowledgment(state, "Agent 4 (Payment)")
            return "ROUTE_TO_R2R"

        # Calculate Maturity Date (Same-day if priority == HIGH & terms == 0)
        inv_date = datetime.strptime(d["invoice_date"], "%Y-%m-%d")
        maturity = inv_date + timedelta(days=d.get("payment_terms_days", 30))
        d["maturity_date"] = maturity.strftime("%Y-%m-%d")

        state.status = f"PAYMENT_SCHEDULED_{d['maturity_date']}_({state.priority}_PRIORITY)"
        print(
            f"[Agent 4 - Payment] Invoice {d['invoice_number']} queued -> {state.status}"
        )
        return "COMPLETED"


# =========================================================
# AGENT 5: R2R (Record-to-Report) Exception Agent
# =========================================================
class R2RAgent:

    def run(self, state: InvoiceState) -> str:
        trigger_high_priority_acknowledgment(state, "Agent 5 (R2R)")
        print(
            f"[Agent 5 - R2R] Executing Direct Payment & GL Reconciliation for {state.data['invoice_number']}."
        )
        state.status = "PAID_AND_RECONCILED_BY_R2R"
        return "COMPLETED"


# =========================================================
# ORCHESTRATOR EXECUTION
# =========================================================
def run_workflow(image_path: str):
    vendor_db = {}  # Empty to trigger Vendor Creation flow
    po_db = {"PO-5001": 50000.00}  # Insufficient for 130,000 invoice

    agent1 = IntakeValidationAgent(po_db)
    agent2 = ProcurementAgent(vendor_db, po_db)
    agent3 = VendorCreationAgent(vendor_db)
    agent4 = PaymentAgent()
    agent5 = R2RAgent()
    agent6 = TaxAgent()

    state = InvoiceState(image_path)
    step = agent1.run(state, recheck=False)

    while step not in ("COMPLETED", "END_INVALID", "END_DUPLICATE"):
        if step == "ROUTE_TO_TAX":
            step = agent6.run(state)
        elif step == "ROUTE_TO_PROCUREMENT":
            step = agent2.run(state)
        elif step == "ROUTE_TO_VENDOR_CREATION":
            step = agent3.run(state, onboarding_completed=True)
        elif step == "RETURN_TO_PROCUREMENT":
            step = agent2.run(state)
        elif step == "RETURN_TO_AGENT_1":
            step = agent1.run(state, recheck=True)
        elif step == "ROUTE_TO_PAYMENT":
            step = agent4.run(state)
        elif step == "ROUTE_TO_R2R":
            step = agent5.run(state)

    agent1.persist_to_dataframe_and_csv(state)
    print(f"\n>>> FINAL STATUS: {state.status} | Priority: {state.priority}")


if __name__ == "__main__":
    run_workflow("urgent_invoice_today.png")

