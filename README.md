# CIST Village Data Dashboard, Faculty Portal and Chatbot

An AI-assisted web application developed for the Centre for Innovation & Social Transformation (CIST), KG Reddy College of Engineering & Technology, Hyderabad.

The platform brings village and project information together through an interactive dashboard, provides a faculty portal for updating content without coding, and allows visitors to ask questions using an AI-powered chatbot.

> **Project Status:** In Development  
> **Project Type:** Team Project – Innovation for Sustainable Development 1

## Project Overview

The Centre for Innovation & Social Transformation (CIST) works with 15 villages across 4 districts. However, information was maintained in separate spreadsheets and paper records, making it difficult to update and access.

This project aims to solve that problem by providing a centralized platform for managing village data, displaying project information and improving communication through a chatbot.

## Key Features

- **Live Data Dashboard:** Displays interactive charts for 12 projects across 15 villages, including available population data.
- **Faculty Portal:** Allows faculty members to sign in and update their work details without requiring coding knowledge.
- **AI-Assisted Content Editing:** Uses AI to improve faculty-written content while allowing faculty members to review and approve changes before publishing.
- **Safe AI Editing:** Protects sensitive contact information and maintains previous versions so that changes can be restored.
- **AI-Powered Chatbot:** Helps visitors find information about villages, projects and courses.
- **Offline Chatbot Support:** Provides basic responses even when the external AI service is unavailable.
- **Transparent Data Display:** Clearly shows incomplete survey information instead of presenting missing data as complete.
- **Secure Authentication:** Includes hashed passwords, account lockout after repeated failed login attempts and password-changing functionality.

## How It Works

The faculty portal allows faculty members to submit information about their work. The server validates the content and sends it to an AI service for improvement.

The faculty member reviews and approves the updated content before it is published on the website. Visitors can then explore the dashboard and interact with the chatbot.

**Content Workflow:**

Faculty Portal → Server Validation → AI Processing → Faculty Approval → Website Publishing → Visitor Access

The AI integration uses Google Gemini as the primary service and Groq as a backup.

## Technologies Used

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Node.js
- **AI Integration:** Google Gemini API, Groq API
- **Other Concepts:** Data Visualization, Authentication, Content Management and AI-assisted Editing

## Team Development

Developed collaboratively by a team of five B.Tech students under the guidance of the Centre for Innovation & Social Transformation (CIST) as part of the Innovation for Sustainable Development 1 course.


## Future Improvements

- Complete the remaining development and testing.
- Improve dashboard data visualization.
- Expand chatbot capabilities.
- Improve the faculty content management experience.
- Enhance overall platform performance and usability.
