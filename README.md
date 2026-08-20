# CogniFlow: AI UI Prototype Builder
**Repository:** [github.com/adjienjeknwc/cogniflow](https://github.com/adjienjeknwc/cogniflow)  
**Author:** Aditi Verma (Product Intern Candidate)

---

## 1. Product Vision & Problem Statement
Designers and product managers spend substantial time translating rough whiteboard sketches or hand-drawn wireframes into digital canvas layouts. Traditional wireframing workflows require manual re-creation of every component, which slows down feedback loops during early-stage product discovery.

**CogniFlow** solves this by automating sketch-to-layout rendering. It parses binary wireframe images or sketch uploads, processes them via a multimodal LLM API, and outputs structured JSON bounds to render editable, interactive layouts on a canvas within 3 seconds.

---

## 2. Core User Experience (UX) Flow
1. **Upload:** User uploads a PNG/JPG wireframe sketch.
2. **AI Synthesis:** The backend streams the image to the Gemini Vision API with system prompt constraints.
3. **Parsing & Handoff:** The backend cleans the API response and sends structured component bounds to the React frontend.
4. **Interactive Canvas:** The frontend renders editable boxes (buttons, inputs, cards) on an HTML5 Canvas, allowing users to resize, drag, or export the layout code.

---

## 3. System Architecture & Data Flow

```mermaid
sequenceDiagram
    participant User
    participant React Frontend (Canvas)
    participant Node.js Backend
    participant Gemini Multimodal API

    User->>React Frontend (Canvas): Uploads UI Sketch (PNG/JPG)
    React Frontend (Canvas)->>Node.js Backend: POST /api/parse-layout (Form Data)
    Node.js Backend->>Gemini Multimodal API: Stream buffer + Strict Schema System Prompt
    Gemini Multimodal API-->>Node.js Backend: Returns raw JSON string inside code block
    Node.js Backend->>Node.js Backend: Execute Regex Sanitization & Coordinate Validation
    Node.js Backend-->>React Frontend (Canvas): Send Sanitized JSON Payload
    React Frontend (Canvas)-->>User: Render interactive boxes on HTML5 Canvas
