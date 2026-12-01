# Credit Card Processing Bot (Automation 360 – AARI for Web)

An intelligent Robotic Process Automation (RPA) solution built on **Automation Anywhere Automation 360 (A360)** and **Automation Anywhere Robotic Interface (AARI for Web)**. This project demonstrates human-in-the-loop collaboration for a financial services call center workflow—automating customer lookup, PDF application generation, e-signature dispatch via **DigiSigner**, status polling, and signed document retrieval.

## ✨ Overview & Use Cases

When an existing customer calls a call center requesting a credit card, the agent initiates an **AARI Web** request using the Customer ID. The bots retrieve customer records, generate a pre-filled credit card application PDF, let the agent verify details, send the document for electronic signature via **DigiSigner**, loop to check signature status, and download the signed copy locally.

Key capabilities demonstrated:
- **Financial Service Human-in-the-Loop Automation**: Seamless handoffs between AARI Web forms and unattended Task Bots.
- **Interactive Form Data Binding**: Reading user input from initial forms and pre-filling downstream verification and status forms.
- **Conditional Looping (`Go to` Action)**: Polling the DigiSigner API until the document envelope reaches `Completed` status.

## 🧭 AARI Process Flow

```text
[1. CustomerIdEntryForm] ──► Agent enters Customer ID (e.g., 1001) & submits
           │
           ▼
[2. CustomerIdSearch.json] ──► Looks up CRM spreadsheet & generates Application PDF
           │
           ├──► (Not Found) ──► [End: Failed]
           ▼
[3. CustomerDetailsDisplayForm] ──► Agent verifies details & clicks 'Send'
           │
           ├──► (Cancelled) ──► [End: Cancelled]
           ▼
[4. SendDocuments.json] ──► Emails generated PDF to customer via DigiSigner
           │
           ▼
[5. CheckforDocumentStatus.json] ◄──┐ (Loops via 'Go to' while status = 'Sent')
           │                        │
           ▼                        │
[6. DownloadDocumentForm] ──────────┘ (Agent clicks 'Check Status')
           │
           ├──► (Status = 'Completed' & Agent clicks 'Download Documents')
           ▼
[7. DownloadAttachment.json] ──► Downloads signed PDF to local 'Signed' folder ──► [End: Completed]
```

## 📂 Project Assets

### 🤖 Task Bots (Repository Files)

| File Name | Description |
| :--- | :--- |
| `CustomerIdSearch.json` | Accepts the Customer ID from the initial form, searches customer records in `ApplicantsDetails.xlsx`, and populates `CreditCardApplication_Template.docx` to generate a ready-to-sign PDF. |
| `SendDocuments.json` | Sends the generated customer application PDF to the customer's email via the **DigiSigner** e-signature API. |
| `CheckforDocumentStatus.json` | Queries the **DigiSigner** API to check the envelope status (`Sent` vs. `Completed`). |
| `DownloadAttachment.json` | Downloads the completed, signed PDF document from **DigiSigner** into the local `Signed` directory. |

### 📝 AARI Web Forms

- **`CustomerIdEntryForm`**: Initial request form where the call center agent inputs the Customer ID.
- **`CustomerDetailsDisplayForm`**: Verification form pre-filled with customer details (Name, Address, Employment, Income, Card Type) allowing the agent to confirm and click **Send**.
- **`DownloadDocumentForm`**: Tracking form displaying the live DigiSigner envelope status (`Sent` / `Completed`) with **Check Status**, **Download Documents**, and **Cancel** actions.

### 📄 Supporting Files & Template Mapping

#### 1. `ApplicantsDetails.xlsx` (Mock CRM Data)
Contains **20 sample customer records** (`Customer Id` `1001` through `1020`) across **15 columns** (`Customer Id`, `Customer Name`, `Address`, `City`, `State`, `Zip`, `Marital Status`, `Date of Birth`, `Phone Number`, `Email Id`, `Employment Status`, `Employer Name`, `Monthly Income`, `Monthly Payment`, `Type of Card`).

#### 2. `CreditCardApplication_Template.docx` (Eagle One Financial Application)
Word template dynamically populated by `CustomerIdSearch.json` using the following placeholder tokens:

| Template Field | Placeholder Token | Source Column (`ApplicantsDetails.xlsx`) |
| :--- | :--- | :--- |
| **Date** | `AA-DATE` | System Execution Date |
| **Customer Name** | `AA-CUSTOMERNAME` | `Customer Name` |
| **Address** | `AA-ADDRESS` | `Address` |
| **City** | `AA-CITY` | `City` |
| **State** | `AA-STATE` | `State` |
| **Zip** | `AA-ZIP` | `Zip` |
| **Marital Status** | `AA-MARITALSTATUS` | `Marital Status` |
| **Date of Birth** | `AA-DOB` | `Date of Birth` |
| **Phone Number** | `AA-PHONENUMBER` | `Phone Number` |
| **Email Id** | `AA-EMAIL` | `Email Id` |
| **Employment Status** | `AA-EMPLOYMENTSTATUS` | `Employment Status` |
| **Employer Name** | `AA-EMPLOYERNAME` | `Employer Name` |
| **Monthly Income** | `AA-MONTHLYINCOME` | `Monthly Income` |
| **Rent / Monthly Payment** | `AA-MONTHLYPAYMENT` | `Monthly Payment` |
| **Type of Card Applying for** | `AA-TYPEOFCARD` | `Type of Card` (`Platinum`, `Gold`, `Silver`) |

### 📁 Local Directory Structure

Configure the working directory (`...\AA\CreditCardProcessing\`) on your Bot Runner machine with the following structure:

```text
CreditCardProcessing/
├── BatchFile/
├── Downloads_Application/
├── Logs/
├── Signed/                                # Destination for downloaded signed PDFs
├── Template/
├── ApplicantsDetails.xlsx                 # Mock CRM spreadsheet (Customer IDs 1001–1020)
└── CreditCardApplication_Template.docx    # Eagle One Financial Word template
```

## 🚀 Prerequisites & External Setup

1. **Automation Anywhere Control Room**: Automation 360 (Community Edition or Enterprise) with **AARI for Web** enabled.
2. **Bot Agent**: Installed and registered on a Windows Bot Runner machine.
3. **DigiSigner Account & API Key**:
   - Create an account at [DigiSigner](https://digisigner.com).
   - Obtain your API key (see the [DigiSigner eSignature API Documentation](https://digisigner.comesignature-api/esignature-api-documentation/)) and configure it in your Control Room variables/credentials.

## 🛠️ Setup & Execution Workflow

1. **Clone the repository and import bots:**
   ```bash
   git clone https://github.com
   ```
   Import `CustomerIdSearch.json`, `SendDocuments.json`, `CheckforDocumentStatus.json`, and `DownloadAttachment.json` into your Automation 360 Control Room.

2. **Prepare local files:**
   Place `ApplicantsDetails.xlsx` and `CreditCardApplication_Template.docx` inside your `CreditCardProcessing` directory and verify folder paths inside the bot variables.

3. **Run the Process in AARI Web:**
   - **Step 1**: Launch the **Credit Card Application Process** in AARI Web, enter a valid Customer ID from `ApplicantsDetails.xlsx` (e.g., `1001` for Steven J Hoy), and click **Submit**.
   - **Step 2**: Review the retrieved customer details in `CustomerDetailsDisplayForm` and click **Send**. The status updates to `Sent`.
   - **Step 3**: Open the DigiSigner email received by the customer, agree to electronic signatures, drag/drop or type the signature, and complete signing.
   - **Step 4**: Return to AARI Web and click **Check Status**. Once the status updates to `Completed`, click **Download Documents**.
   - **Step 5**: Verify the signed PDF inside the local `Signed` folder.

## 🤝 Contributing

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-enhancement`).
3. Export your updated A360 bot JSON files and commit your changes (`git commit -m 'Update bot logic'`).
4. Push to the branch (`git push origin feature/your-enhancement`).
5. Open a Pull Request.
