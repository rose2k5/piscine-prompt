## Exercise 2: Instruction Refinement
### Objective: Convert vague requests into precise prompts.

### 1. Start with a vague request like: “Tell me about AI.”
 ### vague
 1. List the types of "Technology"
**Model response (ChatGpt)**
Technology can be grouped into different categories depending on its use:
- Information Technology (IT)
- Communication Technology
- Medical Technology
- Educational Technology
- Industrial Technology
- Artificial Intelligence (AI) Technology
- Cloud Technology
- Software Technology
- Hardware Technology
- Network Technology
- Robotics Technology
- Cybersecurity Technology
### 2. Refine it step by step into a clear instruction, e.g.
 **Refined prompts into a clear Instruction**
1. List and explain the types of technology in Software Engineering.
2. Which of them is more important to a software engineer and why?
3. Which one should a beginner software engineer start with?

In software engineering, the main technologies include:
**Model response (ChatGPT)**
- Programming Languages
Languages used to build software. Examples: Python, Java, JavaScript, C++, C#. They are used to write the logic behind applications.

- Web Technologies
Technologies used to build websites and web apps.
Examples: HTML, CSS, JavaScript, React, Angular, Node.js.

- Database Technology
Used to store and manage data.
Examples: MySQL, PostgreSQL, MongoDB, Oracle Database.

- Cloud Technology
Used to host applications and store data online.
Examples: AWS, Microsoft Azure, Google Cloud.

- Version Control Technology
Used to track code changes and collaborate with others.
Example: Git and GitHub.

- DevOps Technology
Used to automate deployment and software development processes.
Tools: Docker, Kubernetes, CI/CD pipelines, Jenkins.

- Cybersecurity Technology
Protects software and data from attacks.
Includes encryption, firewalls, authentication systems.

- Artificial Intelligence & Machine Learning Technologies
Used to build smart applications that learn from data.
Libraries/Tools: TensorFlow, PyTorch, OpenAI APIs.

3. Which of them is more important to a software engineer and why?
**Model Response(ChatGPT)**
- Programming Languages + Version Control + Databases are the most important for a software engineer. Why?

- You cannot build software without writing code → Programming languages are the foundation.
- You need to store and manage data → Databases are essential.
- You need to work professionally and collaborate with others → Version control (Git) is required.
- These three form the core skills of every software engineer.

- Other technologies (cloud, AI, DevOps, cybersecurity) are important but usually learned after mastering the basics.

4. Which one should a beginner software engineer start with?
- A beginner should start with:
- Programming Basics (Learn one language first — Python or JavaScript is recommended)
- Git & GitHub (Learn version control early)
- Basic Database Concepts
- Basic Web Development (HTML, CSS, JavaScript if interested in web)
- Start with fundamentals before advanced technologies like AI, cloud computing, or DevOps.

### Compare outputs and note differences.
The first question was broad, so the answer stayed general and gave an overview. 
The second question focused on software engineering, which made the response more detailed and specific with examples. 
The third question went a step further by asking about importance, so it built on the second question and allowed for deeper explanation and reasoning.

Overall, as the questions became more focused and connected, the answers became deeper and more meaningful.

## Exercise 3: Parameter Experimentation
**-Objective: Understand how parameters affect output diversity.**
### Using the same prompt with temperature = 0.2 and then with temperature = 0.9.
**-Temperature = 0.2 (Low Randomness – Structured and Factual)**
- Low temperature produces structured and standard answers.
- Types of Technology:
- Information Technology (IT)
- Communication Technology
- Medical Technology
- Educational Technology
- Industrial Technology
- Agricultural Technology
- Transportation Technology
- Energy Technology

**-Temperature = 0.9 (High Randomness – Creative and Varied)**
- High temperature generates broader and more diverse classifications.
- Types of Technology:
- Digital Technology
- Artificial Intelligence Technology
- Biotechnology
- Blockchain Technology
- Cloud Technology
- Green Technology
- Space Technology
- Robotics Technology
- Smart Technology
- Cybersecurity Technology

**- Repeat with different top-p values (e.g., 0.5 vs 1).**
**-Model Response (ChatGPT)**
**-Top-p = 0.5 (Balanced Output)**
Top-p 0.5 limits responses to the most probable terms while allowing slight variation.
- Types of Technology:
- Information and Communication Technology (ICT)
- Medical Technology
- Educational Technology
- Industrial Technology
- Agricultural Technology
- Energy Technology
- Transportation Technology

**-Top-p = 1 (Maximum Flexibility – Broad Output)**
- Top-p 1 allows full probability distribution, producing the widest classification.
- Types of Technology:
- Information Technology
- Artificial Intelligence Technology
- Robotics Technology
- Biotechnology
- Cloud Computing Technology
- Blockchain Technology
- Cybersecurity Technology
- Agricultural Technology
- Transportation Technology
- Space Technology
- Green Technology
- Internet of Things (IoT) Technology
-Quantum Computing Technology

**-Simple Explanation**
Temperature 0.2 → Predictable and standard answers
Temperature 0.9 → Creative and diverse answers
Top-p 0.5 → Controlled but flexible answers
Top-p 1 → Broadest and most inclusive output

## 3.Record how the style, randomness, and focus of responses change.
### Analysis of the vague prompt based on O.2 and 0.9 temperature, top-p 0.5 and top-p 0.1**
**Vague prompt - "List the types of "Technology"**
When the parameters change, the way the model answers also changes. With a low temperature like 0.2, the response is usually clear, structured, and focused on common ideas. It stays close to standard information and feels more predictable.

When the temperature is higher, like 0.9, the answer becomes more creative and open. It may include broader ideas and sometimes less common classifications because there is more randomness.

For Top-p 0.5, the response feels balanced. It only picks the most likely words but still allows a little variation. With Top-p 1, the output becomes more flexible and includes a wider range of possible ideas.

In general, lower values make the answer more focused and direct, while higher values increase creativity and variation.

### Analysis of the *Refined prompts into a clear Instruction prompt based on O.2 and 0.9 temperature, top-p 0.5 and top-p 0.1**
1. List and explain the types of technology in Software Engineering.
2. Which of them is more important to a software engineer and why?
3. Which one should a beginner software engineer start with?
