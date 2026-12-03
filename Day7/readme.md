# Day 7 – Agentic AI Bakery Order Assistant

## Project Overview

The Day 7 project is an **Agentic AI-powered Bakery Order Assistant** designed to automate customer order handling while keeping the bakery owner involved in the final approval process.

The application uses a Large Language Model (LLM) to understand customer messages, extract structured order details, calculate the order total, and request human approval before saving an order.

## Key Features

- **Natural Language Order Understanding:** Understands customer messages and extracts order information.
- **Structured Order Extraction:** Uses Pydantic models to extract customer name, cake item, quantity, pickup date and eggless preference.
- **Automatic Price Calculation:** Calculates the total using predefined bakery menu prices.
- **Human-in-the-Loop Approval:** Pauses the workflow and asks the owner to approve or decline an order.
- **Order Management:** Saves approved orders in a CSV file.
- **Workflow Management:** Uses LangGraph to control the order-processing workflow.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Groq | LLM inference |
| GPT-OSS-120B | Language model |
| LangChain | LLM integration |
| LangGraph | Agent workflow orchestration |
| Pydantic | Structured order validation |
| CSV | Order storage |
| python-dotenv | Environment variable management |

## Project Structure

```text
Day7/
│
├── app.py
├── graph.py
├── tools.py
├── requirements.txt
│
├── data/
│   └── orders.csv
│
└── tests/
    └── test.csv
```

## Bakery Menu

| Item | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

## Agent Workflow

The application uses a LangGraph StateGraph with four main nodes:

1. **Sales Node:** Extracts order details from the customer's message using structured LLM output and calculates the total amount.
2. **Owner Approval Node:** Pauses the workflow using LangGraph's interrupt mechanism and requests approval from the owner.
3. **Operations Node:** Saves the order to `data/orders.csv` only after approval.
4. **Decline Node:** Returns a response when the owner does not approve the order.

### Workflow Diagram

```text
Customer Message
       |
       v
   Sales Node
       |
       v
 Owner Approval
       |
       v
   Decision
    /     \
  Yes      No
   |        |
   v        v
Operations  Decline
   |        |
   v        v
Save CSV   Response
```

## How Human-in-the-Loop Works

Human-in-the-Loop (HITL) allows a human to review and approve an AI-generated action before it is executed.

In this project:

- The AI prepares the order.
- The workflow pauses and displays the order details to the owner.
- The owner enters `yes` or `no`.
- If approved, the order is saved.
- If declined, the customer receives a decline response.

This ensures that the AI does not independently confirm orders without owner approval.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/AKULACHAITANY/24P31A4403_DriveReady_OPC_2026.git
```

### 2. Navigate to Day7

```bash
cd 24P31A4403_DriveReady_OPC_2026/Day7
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure the API key

Create a `.env` file inside the Day7 folder:

```env
GROQ_API_KEY=your_groq_api_key
```

Keep the API key private. Do not upload `.env` to GitHub.

### 7. Run the application

```bash
python app.py
```

## Sample Customer Queries

- I am Rajesh. I need 3 plum cakes for December 5.
- I want 5 cupcakes.
- Can I get an eggless chocolate cake?
- I need 2 plum cakes for tomorrow.

The application extracts the order details and asks the owner for approval.

## Sample Order Output

```text
OWNER, approve?

Rajesh · 3 x plum cake · December 5
eggless=False · Rs 1500

yes / no:
```

After approval, the order is appended to `data/orders.csv`.

## Learning Outcomes

Through this implementation, the following concepts were explored:

- Building LLM-powered applications.
- Structured output generation using Pydantic.
- Creating agent workflows with LangGraph.
- Managing workflow state.
- Implementing Human-in-the-Loop approval.
- Handling workflow interruptions and resuming execution.
- Saving approved actions using CSV files.

## Future Enhancements

- Customer-facing web interface.
- Persistent database integration.
- Order status tracking.
- Payment gateway integration.
- Delivery management.
- Improved conversation memory.

---

**Day 7 Learning Focus:** Agentic AI, LangGraph workflows, structured output and Human-in-the-Loop approval.
