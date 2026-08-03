# Samkitec

Samkitec is a payroll and compliance management system built to simplify employee payroll processing and reduce the manual effort involved in salary calculations and compliance verification. The project manages employee records, attendance, payroll generation, payroll history, and statutory compliance through a modular application structure.

## Overview

The main objective of this project was to understand how a real-world payroll system works while building a scalable application that separates different responsibilities into independent modules. The system records employee attendance, processes payroll, maintains payroll history, and validates payroll data against common statutory compliance requirements before payroll is finalized.

## Technologies

The application was developed using HTML, CSS, and JavaScript with Firebase Authentication for secure user access and Cloud Firestore as the backend database.

## Project Structure

```text
Samkitec
├── assets
├── backend
├── components
├── complianceRules
├── services
├── Login.jsx
├── Dashboard.jsx
├── PayrollHistory.jsx
```

## Running the Project

Clone the repository using:

```bash
git clone https://github.com/marronken/samkitec.git
```

Move into the project directory.

```bash
cd samkitec
```

Install the required dependencies.

```bash
npm install
```

Start the application.

```bash
npm start
```

## Learning Experience

Developing Samkitec gave me practical experience in designing modular applications, integrating Firebase Authentication with Cloud Firestore, implementing payroll calculation logic, and building a rule-based compliance validation system. It also helped me improve my understanding of frontend and backend integration while working on a larger project than typical academic assignments.

## Future Scope

The project is still evolving, and future updates will focus on Docker containerization, Kubernetes deployment, AI-assisted payroll anomaly detection, reporting and analytics, email notifications, and support for managing multiple organizations from a single platform.
 Author
Mohd Kashan Anwar
GitHub: https://github.com/marronken
