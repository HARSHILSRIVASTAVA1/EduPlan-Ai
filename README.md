🚀 EduPlan AI: The Intelligent Learning Navigator

The Future of Structured Education

EduPlan AI is an intelligent learning navigator and study management platform designed to eliminate student information overload and disorganized knowledge. By leveraging Retrieval-Augmented Generation (RAG) and Large Language Models (LLMs), we transform complex academic goals into clear, actionable, and visually organized learning paths.

💡 The Critical Problem

Today's students are overwhelmed by the sheer volume of digital resources and often lack a clear, adaptive strategy for mastering complex subjects. This leads to:

Analysis Paralysis: Too many documents, videos, and links spread across different apps.

Inefficient Planning: Difficulty bridging the gap between a course syllabus and a personalized daily study schedule.

Knowledge Gaps: An inability to clearly visualize how mastered and unmastered topics connect.

✨ Core Features: Three Pillars of Intelligence

EduPlan AI centralizes all learning activities into a single, cohesive dashboard, driven by three AI-powered engines.

1. 🧠 The AI Planner

Function: Automatically ingests academic goals and generates a dynamic, structured learning roadmap. This includes generating granular weekly objectives, defining key milestones, and creating adaptive schedules tailored to the user's progress.

Value: Converts abstract aspirations into concrete, prioritized study tasks.

2. 🔍 Content Assistant (RAG Powered)

Function: Curates and centralizes all necessary learning materials—articles, video transcripts, uploaded PDFs—aligning them perfectly with the AI Planner's objectives.

Interactive RAG: The curated content forms an indexable knowledge base. Users can engage in direct Q&A and chat with the source material, getting answers and explanations that are 100% grounded in the specific resources for the current topic (Set).

3. 🕸️ The Knowledge Map (The Sets Architecture)

Our unique visualization layer provides spatial understanding of knowledge mastery, powered by an interactive node-based graph.

Sets (Nodes): Each node on the map, called a "Set," is the atomic unit that logically combines a Planner Objective with its Curated Content.

Interactivity: Built with React Flow, the map allows students to visually track progress, see dependencies, drag/drop nodes, and click any Set to instantly load its content and RAG chat interface.

4. 📈 Progress & Gap Analysis

Function: Visualizes student performance data, calculates mastery levels, and executes an AI-driven Knowledge Gap Analysis. This pinpoints weak topics and automatically suggests new learning Sets to close those gaps.

💻 Technical Architecture

Component

Technology

Role in System

Frontend/UI

React & Tailwind CSS

Responsive, modern interface for the Dashboard and components.

Visualization

React Flow

Core library for the interactive, node-based Knowledge Map.

Backend/API

Python (FastAPI)

High-speed, robust server for hosting LLM and RAG endpoints.

AI/RAG Core

Gemini/OpenAI API + ChromaDB

LLM for generating structured plans; ChromaDB for vector storage and semantic retrieval for Q&A.

🎯 Minimum Viable Product (MVP) Focus

Our immediate development focus is to deliver a functional proof-of-concept for the following:

Dashboard Shell: Complete React/Tailwind structure with all main sections and placeholders.

Knowledge Map (Basic): A functional, drag-and-drop React Flow instance showcasing the custom-styled Set nodes and connections.

RAG Demonstration: A pipeline to ingest local text/PDF, index it, and respond accurately to user queries based solely on that context.

🛠️ Setup Instructions

Clone the repository.

Install dependencies: npm install @xyflow/react and all standard dependencies.

Run the development server: npm run dev
