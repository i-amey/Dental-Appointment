# Dental Appointment Management System

A conversational AI application that automates dental appointment management using **LangGraph** and **Grok-4 (xAI)**. The project showcases a **multi-agent architecture**, where multiple specialized AI agents collaborate to understand user requests and perform appointment-related operations through natural language conversations.

---

# Project Overview

The application enables patients and clinic staff to interact with the system using everyday language to perform common appointment management tasks, including:

* Viewing doctor schedules and available appointment slots
* Scheduling new dental appointments
* Cancelling existing appointments
* Rescheduling appointments to different dates or times

Instead of relying on a single monolithic AI, the system employs a **Supervisor Agent** that identifies the user's intent and delegates the request to the most suitable specialized agent. This makes the project an effective demonstration of agent orchestration using LangGraph.

---

# System Architecture

## Multi-Agent Workflow

The application follows a centralized routing architecture where one supervisor coordinates several domain-specific agents.

```
                     ┌───────────────┐
                     │   Supervisor  │
                     │ Intent Router │
                     └──────┬────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
 ┌──────────────┐   ┌──────────────┐   ┌────────────────┐
 │ Information  │   │   Booking    │   │ Cancellation   │
 │    Agent     │   │    Agent     │   │     Agent      │
 └──────────────┘   └──────────────┘   └────────────────┘
                            │
                            ▼
                    ┌────────────────┐
                    │ Rescheduling   │
                    │     Agent      │
                    └────────────────┘
```

---

# Agent Responsibilities

### Supervisor Agent

* Interprets user requests.
* Determines the underlying intent.
* Routes conversations to the appropriate specialized agent.
* Handles intents such as:

  * Information requests
  * Appointment booking
  * Appointment cancellation
  * Appointment rescheduling
  * Conversation termination

### Information Agent

Responsible for retrieving appointment-related information, including:

* Available appointment slots
* Doctor schedules
* Existing patient appointments

### Booking Agent

Handles the appointment creation process by:

* Gathering booking details
* Validating availability
* Confirming and recording appointments

### Cancellation Agent

Processes requests to remove previously scheduled appointments.

### Rescheduling Agent

Moves existing appointments to new available time slots after verifying availability.

---

# Technology Stack

| Technology       | Purpose                                      |
| ---------------- | -------------------------------------------- |
| **LangGraph**    | Agent orchestration and workflow execution   |
| **LangChain**    | LLM integration and tool management          |
| **Grok-4 (xAI)** | Natural language understanding and reasoning |
| **Pandas**       | Reading and updating appointment records     |
| **Pydantic**     | Data validation and structured outputs       |

---

# Project Directory Structure

```
dental_agent_project/
│
├── main.py
├── doctor_availability.csv
├── requirements.txt
│
├── dental_agent/
│   ├── agent.py
│   │
│   ├── config/
│   │   └── settings.py
│   │
│   ├── models/
│   │   └── state.py
│   │
│   ├── tools/
│   │   ├── csv_reader.py
│   │   └── csv_writer.py
│   │
│   ├── agents/
│   │   ├── supervisor.py
│   │   ├── info_agent.py
│   │   ├── booking_agent.py
│   │   ├── cancellation_agent.py
│   │   └── rescheduling_agent.py
│   │
│   └── workflows/
│       └── graph.py
```

### File Description

* **main.py** – Starts the interactive chatbot.
* **doctor_availability.csv** – Stores doctor schedules and appointment records.
* **agent.py** – Initializes the LLM and registers tools.
* **settings.py** – Loads environment variables and model configuration.
* **state.py** – Defines the shared conversation state.
* **csv_reader.py** – Contains data retrieval utilities.
* **csv_writer.py** – Contains appointment modification utilities.
* **supervisor.py** – Performs intent detection and routing.
* **info_agent.py** – Handles informational queries.
* **booking_agent.py** – Creates appointments.
* **cancellation_agent.py** – Cancels appointments.
* **rescheduling_agent.py** – Updates appointment timings.
* **graph.py** – Defines the LangGraph workflow.

---

# Installation

## Prerequisites

* Python 3.10+
* Valid xAI API key for Grok-4

## Setup

### Clone the repository

```bash
cd dental_agent_project
```

### Create and activate a virtual environment

```bash
python -m venv venv

# Linux/macOS
source venv/bin/activate

# Windows
venv\Scripts\activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Configure environment variables

Create a `.env` file inside the project directory.

```env
XAI_API_KEY=your_api_key_here
MODEL_NAME=grok-4
TEMPERATURE=0
```

Replace `your_api_key_here` with your xAI API key before running the project.

---

# Running the Application

Launch the chatbot using:

```bash
python main.py
```

Once started, users can communicate with the assistant using natural language.

---

# Sample Conversations

## View Available Slots

```
User:
Show me available orthodontist appointments.

Assistant:
The following slots are currently available:

• May 10, 2026 – 9:00 AM
• May 10, 2026 – 10:00 AM
• May 12, 2026 – 2:00 PM

Doctor: Dr. Emily Johnson
```

---

## Schedule an Appointment

```
User:
Book patient 1000082 with Dr. Emily Johnson on May 10 at 9 AM.

Assistant:
The requested slot is available.

Your appointment has been confirmed.

Patient ID: 1000082
Doctor: Dr. Emily Johnson
Date: May 10, 2026
Time: 9:00 AM
Specialization: Orthodontist
```

---

## Retrieve Patient Appointments

```
User:
Show appointments for patient 1000048.

Assistant:
Patient 1000048 currently has:

• May 8, 2026 – 9:00 AM
  Dr. John Doe
  General Dentist
```

---

## Cancel an Appointment

```
User:
Cancel patient 1000082's appointment on May 10 at 9 AM.

Assistant:
The appointment has been successfully cancelled.
```

---

## Reschedule an Appointment

```
User:
Move patient 1000082's appointment from May 10 at 9 AM to May 12 at 10 AM.

Assistant:
The requested slot is available.

Your appointment has been successfully rescheduled.

New Date:
May 12, 2026

Time:
10:00 AM

Doctor:
Dr. Emily Johnson
```

---

# Supported Dental Specializations

The system currently supports appointments for:

* General Dentist
* Oral Surgeon
* Orthodontist
* Cosmetic Dentist
* Prosthodontist
* Pediatric Dentist
* Emergency Dentist

---

# Appointment Dataset

Appointment information is maintained inside `doctor_availability.csv`.

| Column              | Description                     |
| ------------------- | ------------------------------- |
| `date_slot`         | Appointment date and time       |
| `specialization`    | Dental specialty                |
| `doctor_name`       | Assigned dentist                |
| `is_available`      | Indicates slot availability     |
| `patient_to_attend` | Patient ID (empty if available) |

---

# Understanding the Workflow

This project demonstrates several important concepts in modern AI application development.

## Intent Recognition

Every user message is first processed by the Supervisor Agent, which classifies the request into one of several predefined intents such as:

* Information lookup
* Booking
* Cancellation
* Rescheduling
* Exit

The model returns structured information describing the detected intent, the selected agent, and the reasoning behind the decision.

---

## Tool-Based Agent Execution

Each specialized agent has access only to the tools required for its task.

For example:

* The Information Agent can retrieve appointment data but cannot modify it.
* The Booking Agent can create appointments.
* The Cancellation Agent removes appointments.
* The Rescheduling Agent updates appointment timings.

This modular design improves maintainability and security.

---

## Shared Conversation State

LangGraph maintains a centralized state throughout the conversation.

The shared state stores:

* Conversation history
* Current intent
* Routing decisions
* Patient information
* Appointment details
* Tool outputs
* Final responses

This allows agents to collaborate without losing context.

---

## Dynamic Workflow Routing

The execution graph changes dynamically based on the user's request.

Typical execution flow:

```
User
      ↓
Supervisor
      ↓
Intent Detection
      ↓
Selected Agent
      ↓
Tool Execution
      ↓
Response
```

Conditional routing ensures that only the relevant components participate in each interaction.

---

## Data Access Layer

The system separates business logic from data storage through dedicated tool modules.

This abstraction makes it straightforward to:

* Replace the CSV backend with a database
* Add validation rules
* Extend query capabilities
* Modify storage logic without changing agent behavior

---

# Configuration

The application can be customized through the `.env` file.

| Environment Variable | Description         | Default  |
| -------------------- | ------------------- | -------- |
| `XAI_API_KEY`        | xAI API key         | Required |
| `MODEL_NAME`         | Language model      | `grok-4` |
| `TEMPERATURE`        | Response randomness | `0`      |

A temperature of **0** produces deterministic and consistent responses, making it suitable for appointment management tasks where reliability is preferred over creativity.
