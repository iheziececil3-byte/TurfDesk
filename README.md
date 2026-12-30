# TurfDesk

**Artificial Grass Business Management & Customer Experience Platform**

TurfDesk is a full-stack business management and customer experience platform designed for an artificial carpet grass retail business.

The project aims to connect customers, staff members, and the business owner through one central digital platform. It will provide customers with easier access to product information and purchase records while helping the business manage its operations, maintain accurate information, and improve customer service through AI integration.

## The Problem

The business currently relies on a combination of handwritten sales records, WhatsApp conversations, and the knowledge of individual staff members to manage customer enquiries and business information.

This creates several operational challenges:

- Product information is not maintained in one central digital location.
- Staff members sometimes need to contact the owner when they cannot confidently answer customer questions.
- Unfamiliarity with product specifications can lead to product misidentification.
- Customers do not have a dedicated platform to access their purchase history or track their orders.
- Business information, including prices, requires updates when circumstances change.
- Certain decisions, particularly negotiated price exceptions, must remain under the owner's authority.

TurfDesk is being developed to address these challenges through structured business records, role-based access, and AI-assisted workflows.

## Project Objectives

The primary objectives of TurfDesk are to:

1. Provide customers with accounts through which they can access their own purchase records and order information.
2. Give customers a convenient way to browse products, access product information, and make enquiries.
3. Provide staff with a centralised platform for accessing verified business information and managing authorised operations.
4. Give the owner administrative control over business information and sensitive decisions.
5. Integrate an AI assistant that can retrieve relevant information from the business knowledge base.
6. Explore controlled AI actions that interact with the application backend while respecting user permissions and approval requirements.
7. Demonstrate a complete application workflow, from frontend interactions to backend processing, database operations, and AI integration.

## Core Features

The following features represent the planned scope of the application.

### Customer Portal

- Customer registration and login.
- Customer profile management.
- Product browsing and information access.
- Product enquiries.
- Access to personal purchase and order history.
- Order status tracking.
- AI-assisted customer support.

### Staff Workspace

- Staff authentication and role-based access.
- Access to verified product information.
- Customer enquiry management.
- Sales and order management within assigned permissions.
- AI-assisted retrieval of business knowledge.
- Escalation of decisions requiring owner authority.

### Owner Dashboard

- Administrative access to business records.
- Product and pricing management.
- Staff and permission management.
- Oversight of customer enquiries, sales, and orders.
- Approval of sensitive business actions.
- Visibility into AI-assisted actions and their audit history.

### AI Integration

TurfDesk will include an AI assistant designed to work with verified business information rather than relying solely on general model knowledge.

Planned AI capabilities include:

- Answering product-related questions.
- Retrieving relevant business information.
- Helping customers understand product specifications.
- Assisting staff with business enquiries.
- Accessing authorised application data through controlled tools.
- Escalating sensitive decisions for human approval.

The AI assistant will not be treated as the source of truth for product specifications, prices, or order status. These will come from the application's verified records.

## User Roles

TurfDesk is designed around three primary user roles:

| Role | Primary responsibility |
|---|---|
| Customer | Access personal records, browse products, make enquiries, and track orders. |
| Staff | Assist customers and manage authorised business operations. |
| Owner / Administrator | Manage the business platform, control permissions, and approve sensitive decisions. |

Access to information and application actions will depend on the authenticated user's role and permissions.

For example, a customer must only be able to access their own purchase and order records. Staff members must not independently approve negotiated price exceptions reserved for the owner.

## Technology Stack

The technology stack will be finalised during the technical planning and architecture stage.

The project is intended to demonstrate the integration of:

- Modern frontend development.
- Backend API development.
- Relational database management.
- Authentication and role-based access control.
- AI integration and Retrieval-Augmented Generation (RAG).
- Model Context Protocol (MCP) for controlled AI-to-application interactions.
- Application security, validation, and audit logging.
- Deployment and production testing.

Specific technologies, libraries, and service providers will be documented here as implementation decisions are finalised.

## Project Architecture

The planned application will consist of the following major components:

1. **Frontend:** Customer portal, staff workspace, and owner dashboard.
2. **Backend:** Application APIs, business logic, authentication, authorisation, and validation.
3. **Database:** Structured storage for users, products, orders, sales, and other business records.
4. **AI and Knowledge Base:** Retrieval of verified business information to support AI-generated responses.
5. **MCP Integration:** Controlled tools through which the AI agent can interact with authorised backend functionality.
6. **Audit and Approval System:** Records of sensitive AI-assisted actions and human approval decisions.

The architecture will be refined as the project requirements are finalised.

## Project Status

<badge color="warning">Planning and requirements definition</badge>

TurfDesk is currently in the planning and requirements-definition stage.

The business research has been conducted, and the initial product direction has been established.

Current focus:

- Documenting the business and its operational workflows.
- Defining product requirements.
- Establishing user roles and permissions.
- Planning the application architecture.
- Designing the AI integration and action-safety model.

Implementation progress and completed features will be documented as development continues.

## Repository Structure

The repository structure will evolve as the project develops.

The planned documentation and evidence organisation includes:

```text
TurfDesk/
├── docs/
│   ├── business.md
│   ├── product-context.md
│   ├── domain-glossary.md
│   ├── roles-and-permissions.md
│   ├── tools.md
│   ├── threat-model.md
│   ├── design-decisions.md
│   └── PRD.md
│
├── evidence/
│
├── README.md
├── .env.example
└── .gitignore
```

This is an initial documentation structure, not a representation of the completed application repository.

## Getting Started

Installation and local development instructions will be added after the application framework, dependencies, database configuration, and environment variables have been finalised.

An `.env.example` file will document the required environment variable names without exposing actual credentials or secrets.

## Security Principles

Security will be an important part of the application design.

The project will follow these principles:

- Passwords must be securely hashed.
- Authentication and authorisation must be enforced on the server.
- Customers must only access their own records.
- Staff permissions must reflect their assigned responsibilities.
- Sensitive business decisions must remain under the appropriate human authority.
- AI tools must operate within explicitly defined permissions.
- Sensitive actions must be recorded in an audit trail.
- Secrets and credentials must never be committed to the repository.

## Project Goals

TurfDesk is being developed as a practical full-stack engineering project.

Beyond building a user interface, the goal is to demonstrate how a real business problem can be translated into a working software application with connected frontend, backend, database, security, and AI components.

The project will prioritise functional workflows, reliable data handling, controlled AI interactions, and measurable engineering outcomes.

## License

License information will be added when the project's distribution and licensing decisions have been finalised.