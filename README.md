# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
### DATE:                                                                            
### REGISTER NUMBER : 
### Aim: To write the prompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics). Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting 

### Explanation - Any one use case from Unit 5 and write the prompt for that with the unit 2 Prompt types given above.

Procedure:
1.	Define the Scenario and Use Case:
Scenario:
The manufacturing industry is looking to reduce manual monitoring and increase efficiency through automation. The system will utilize IoT devices and embedded controllers to automate equipment, monitor performance, and enable predictive maintenance. The goal is to streamline the production process, minimize downtime, and enhance energy efficiency.
Target Audience:
Manufacturing companies, specifically in sectors like automotive, electronics, and food processing, where automation can significantly improve productivity.

Main Objectives:

•	Improve production efficiency by 30%.
•	Minimize machinery downtime with predictive maintenance.
•	Enable real-time monitoring and remote control of manufacturing systems.
•	Reduce energy consumption by optimizing processes.
 
2.	Identify Prompt Patterns for Each Design Aspect:
Idea Generation Prompts:

Comparative Analysis Prompt
Definition: Asking for a comparison between two or more concepts, often highlighting similarities and differences.
•	"Compare and contrast deep learning and machine learning."
•	"How do renewable and non-renewable energy sources differ?"

Experiential Perspective Prompt:
> 	“As a software engineer, what are the benefits of using cloud computing in your projects?”
>  “From a student’s perspective, describe the challenges of online learning.”

Everyday Functioning Prompts:
*	  “Describe the role of machine learning in everyday apps like YouTube or Netflix."
*	 	“How is encryption used in daily life when sending WhatsApp messages?”

Universal Prompt Structures:
^ 	“Explain [concept] in simple terms with an example.”
^  “Explain the process of [task] step by step.”

Prompt Size Limitations:
&  	“Translate this 5000-word essay into Tamil.”
→ Manageable chunks: “Translate the first 1000 words into Tamil, then continue.”
&  “Give me 50 examples of AI applications.”
→ Adjust for size: “Give me 10 AI applications at a time.”



## 1. ZERO-SHOT PROMPTING

### Definition

Zero-shot prompting is a technique where the AI model is given a task without providing any examples. The model generates an answer based on its existing knowledge.

### Prompt

"Explain how IoT-based automation can improve manufacturing efficiency. Describe the role of sensors, embedded controllers, predictive maintenance and real-time monitoring. Also explain how automation reduces machine downtime and energy consumption."

### Generated Output

IoT-based automation improves manufacturing efficiency by connecting machines, sensors and controllers through a network.

Sensors collect real-time information such as temperature, vibration, pressure and energy consumption. Embedded controllers process this information and control machines automatically.

Predictive maintenance helps identify possible machine failures before they occur. Real-time monitoring allows managers to observe production activities remotely.

Automation reduces manual work, minimizes downtime, improves product quality and optimizes energy usage.

### Observation

The AI generated a relevant answer without requiring any examples. However, the output was general and lacked detailed practical examples.

---

## 2. FEW-SHOT PROMPTING

### Definition

Few-shot prompting provides a small number of examples before asking the AI to perform a similar task. This helps the model understand the expected format and response pattern.

### Prompt

"Analyze the following manufacturing problems and suggest suitable IoT solutions.

Example 1:

Problem: Machine overheating.

Solution: Install temperature sensors to monitor machine temperature and generate alerts when the temperature exceeds the safe limit.

Example 2:

Problem: Excessive energy consumption.

Solution: Use smart energy meters to monitor electricity usage and optimize machine operating schedules.

Now solve the following:

Problem: Frequent machine breakdowns and unexpected production delays.

Provide the solution in the same format with the problem, IoT solution and expected result."

### Generated Output

Problem: Frequent machine breakdowns and unexpected production delays.

Solution: Install vibration sensors and temperature sensors on machines to continuously monitor their condition. Use predictive maintenance algorithms to identify abnormal patterns and generate early warning alerts.

Expected Result: Reduced unexpected machine failures, improved equipment reliability and increased production efficiency.

### Observation

The AI followed the given examples and generated an answer in the expected format. The output was more structured and consistent than zero-shot prompting.

---

## 3. CHAIN OF THOUGHT PROMPTING

### Definition

Chain of Thought prompting encourages the AI to break a complex problem into smaller logical steps before presenting a conclusion.

### Prompt

"A manufacturing company frequently experiences machine failures, production delays and high energy consumption.

Analyze this problem systematically:

1. Identify the major causes.
2. Determine what data should be collected using IoT sensors.
3. Explain how the collected data can be analyzed.
4. Suggest suitable automation solutions.
5. Present the expected improvements.

Provide a clear step-by-step explanation and a final recommendation."

### Generated Output

**Step 1: Identify the Problems**

The major problems include unexpected machine failures, inefficient production schedules and excessive energy consumption.

**Step 2: Collect Data**

Install temperature, vibration, pressure and energy monitoring sensors to collect machine performance data.

**Step 3: Analyze Data**

Use data analytics and machine learning techniques to identify abnormal machine behavior and predict possible failures.

**Step 4: Implement Automation**

Integrate IoT sensors with embedded controllers to automate machine operations and generate maintenance alerts.

**Step 5: Expected Improvements**

The system can help reduce downtime, improve production efficiency and optimize energy consumption.

**Final Recommendation**

Implement an IoT-based smart manufacturing system with predictive maintenance and real-time monitoring.

### Observation

The AI divided the complex problem into logical steps and generated a systematic solution. This improved the clarity and organization of the answer.

---

## 4. PERSONA PATTERN

### Definition

Persona prompting assigns a specific role or identity to the AI model to generate responses from a particular professional perspective.

### Prompt

"Act as an experienced Industrial Automation Engineer with expertise in IoT, embedded systems and smart manufacturing.

A manufacturing company wants to automate its production process.

As an automation engineer, suggest a complete solution using IoT sensors, embedded controllers, predictive maintenance and real-time monitoring.

Explain the hardware requirements, software requirements, implementation process and expected benefits. Use professional technical language."

### Generated Output

As an Industrial Automation Engineer, I recommend implementing an IoT-based smart manufacturing system.

**Hardware Requirements:**

- Temperature sensors for heat monitoring.
- Vibration sensors for machine condition monitoring.
- Energy meters for electricity measurement.
- ESP32 or industrial PLC controllers for automation.
- Industrial communication modules for connectivity.

**Software Requirements:**

- IoT monitoring platform.
- Database for storing machine data.
- Dashboard for real-time visualization.
- Machine learning models for predictive maintenance.

**Implementation Process:**

1. Install sensors on manufacturing equipment.
2. Connect sensors to embedded controllers.
3. Transmit collected data to the monitoring platform.
4. Analyze machine performance data.
5. Generate alerts when abnormal conditions are detected.
6. Use the dashboard for remote monitoring.

**Expected Benefits:**

- Improved equipment reliability.
- Reduced unexpected downtime.
- Better production management.
- Optimized energy consumption.
- Improved operational efficiency.

### Observation

The AI generated a professional response from the perspective of an automation engineer. The output included technical components and practical implementation steps.

---

## 5. REVERSE PROMPTING

### Definition

Reverse prompting is a technique in which the AI is asked to identify or construct the prompt that could generate a given output or achieve a specified result.

### Prompt

"I want to develop an IoT-based smart manufacturing system that monitors machine temperature, vibration and energy consumption, predicts equipment failures and generates maintenance alerts.

Create a detailed and effective AI prompt that can be used to generate a complete project proposal for this system.

The prompt should include project objectives, hardware components, software requirements, system architecture, implementation steps, expected results and future scope."

### Generated Output

**Suggested Prompt:**

"Act as an IoT and Industrial Automation Expert. Design a complete IoT-based smart manufacturing system that monitors machine performance and predicts equipment failures.

Include the following sections:

1. Project Introduction.
2. Problem Statement.
3. Project Objectives.
4. Hardware Components.
5. Software Requirements.
6. System Architecture.
7. Working Principle.
8. Implementation Steps.
9. Expected Results.
10. Future Enhancements.

Explain each section using clear technical language and practical manufacturing examples."

### Observation

The AI generated a detailed prompt based on the given project requirements. This technique helps users construct better prompts for complex tasks.

---

## 6. GRAPH PROMPTING

### Definition

Graph prompting represents information through nodes and connections. It helps the AI understand relationships between different components and processes.

### Prompt

"Create a graph-based representation of an IoT-based smart manufacturing system.

Show the relationships between:

- IoT Sensors
- Embedded Controllers
- Cloud Platform
- Data Analytics
- Predictive Maintenance
- Alert System
- Machine Control
- Production Dashboard

Explain the data flow and connections between these components."

### Generated Output

The AI identified the following system flow:

```text
        IoT Sensors
             |
             v
    Embedded Controllers
             |
             v
       Cloud Platform
             |
             v
       Data Analytics
             |
       +-----+------+
       |            |
       v            v
 Predictive      Production
 Maintenance     Dashboard
       |
       v
   Alert System
       |
       v
  Machine Control
```

### Explanation

1. IoT sensors collect machine performance data.
2. Embedded controllers receive and process sensor readings.
3. The cloud platform stores the collected information.
4. Data analytics identifies abnormal machine conditions.
5. Predictive maintenance estimates possible equipment failures.
6. The alert system notifies operators about potential problems.
7. Machine control and the production dashboard support monitoring and operational decisions.

### Observation

Graph prompting helped represent the relationships and data flow between different components of the manufacturing system. It improved the understanding of system architecture.

---

## 7. ACTIVE PROMPTING

### Definition

Active prompting is a technique where the AI asks relevant questions to collect missing information before generating a detailed response. It helps improve the relevance and accuracy of the output.

### Prompt

"I want to design an IoT-based smart manufacturing automation system. Before suggesting a solution, ask me five important questions about the manufacturing environment, machine types, sensors, communication requirements and budget.

After collecting my answers, generate a suitable automation solution with hardware, software, architecture and implementation steps."

### Generated Output

The AI asks the following questions:

1. What type of manufacturing industry is involved?
2. How many machines need to be monitored?
3. Which machine parameters should be monitored?
4. Is cloud-based or local monitoring preferred?
5. What is the available project budget?

Based on the collected information, the AI can suggest suitable sensors, controllers, communication technologies and monitoring platforms.

### Observation

Active prompting helped identify missing requirements by asking relevant questions before generating the final solution. This produced more context-specific recommendations.

---

## COMPARISON OF PROMPTING TECHNIQUES

| Prompt Pattern | Main Purpose | Output Quality |
|---|---|---|
| Zero-shot | Generate answers without examples | General |
| Few-shot | Follow given examples | Structured |
| Chain of Thought | Solve complex problems step by step | Systematic |
| Persona | Generate role-based responses | Professional |
| Reverse Prompting | Construct effective prompts | Detailed |
| Graph Prompting | Represent component relationships | Visual and organized |
| Active Prompting | Collect missing information | Context-specific |

---

## EVALUATION USING RUBRICS

The generated outputs can be evaluated using the following rubric. Each criterion is scored out of 5.

| Evaluation Criteria | Description |
|---|---|
| Relevance | How well the output matches the given task |
| Accuracy | Correctness of the technical information |
| Clarity | How easily the output can be understood |
| Completeness | Whether all required information is included |
| Structure | Organization and presentation of the output |

**Total Score: 25 Marks**

### Sample Evaluation

| Prompt Pattern | Relevance | Accuracy | Clarity | Completeness | Structure | Total |
|---|---:|---:|---:|---:|---:|---:|
| Zero-shot | 4 | 4 | 4 | 3 | 4 | 19 |
| Few-shot | 5 | 4 | 5 | 4 | 5 | 23 |
| Chain of Thought | 5 | 4 | 5 | 5 | 5 | 24 |
| Persona | 5 | 4 | 5 | 5 | 5 | 24 |
| Reverse | 4 | 4 | 5 | 4 | 5 | 22 |
| Graph | 5 | 4 | 5 | 4 | 5 | 23 |
| Active | 5 | 4 | 5 | 5 | 5 | 24 |

*Note: These are illustrative evaluation scores for the generated sample outputs, not actual measured scores from multiple AI tools.*

---

## RESULT

The experiment was successfully performed by generating prompts using seven different prompting techniques for the IoT-based smart manufacturing automation use case. The generated outputs were compared and evaluated using a rubric based on relevance, accuracy, clarity, completeness and structure. The experiment demonstrated that different prompting techniques influence the quality and effectiveness of AI-generated responses. Chain of Thought, Persona and Active Prompting provided structured and context-specific outputs, while Graph Prompting helped represent system relationships effectively.

# Result: The various types of Prompts are executed successfully with generated the report.
