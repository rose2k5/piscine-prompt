## Exercise 3: Parameter Experimentation

### Objective: Understand how parameters affect output diversity.

1. Using the same prompt with temperature = 0.2 and then with temperature = 0.9.
-  List the types of technology in Software Engineering.

## Model Response (ChatGPT)

**-Temperature = 0.9 (High randomness — Broader and more expressive)**
- Software Engineering includes many technologies that work together. There are programming languages for building applications, databases for handling information, networking technologies for communication between systems, testing tools for checking software quality, cloud platforms for hosting applications, DevOps tools for automation, cybersecurity technologies for protection, and even artificial intelligence frameworks for building smart systems.
This answer is wider and includes more possibilities.

**-Temperature = 0.2 (Low randomness — Direct and structured)**
- The types of technology in Software Engineering include programming languages used to write software, data structures and algorithms used to solve problems efficiently, databases used to store data, version control systems used to manage code changes, operating systems that allow software to run, and cloud technologies used to deploy applications.
This answer is clear, focused, and only includes the main categories.

2. Which of the technology should a beginner software engineer start with?

**-Temperature = 0.9 (High randomness — Broader and more flexible)**
- A beginner can start with programming, but the path may vary depending on interest. Some may begin with web development, others with mobile apps or even robotics. However, learning how to code and think logically remains the most important starting point because it builds problem-solving skills.

**-Simple Explanation**

Temperature 0.2 → Predictable and standard answers
Temperature 0.9 → Creative and diverse answers


## 2. Repeat with different top-p values (e.g., 0.5 vs 1).**

## Model Response to vague question (ChatGPT)**
- List the types of technology in Software Engineering.

**-Top-p = 0.5 (Selective and controlled output)**
- The main types of technology in Software Engineering are programming languages, databases, data structures and algorithms, and version control systems.
This version focuses only on the most essential technologies.

**-Top-p = 1 (Open and diverse output)**
- Software Engineering involves programming technologies, database systems, networking tools, operating systems, testing frameworks, cloud computing, DevOps automation, cybersecurity tools, artificial intelligence systems, mobile development technologies, and web development frameworks.
This version allows many more ideas to appear in the answer.

- Which of the technology should a beginner software engineer start with?

**-Top-p = 0.5 (Selective and controlled)**
- A beginner should start with programming fundamentals and basic problem-solving. These are the most important and practical skills needed at the beginning.

**-Top-p = 1 (More open and diverse)**
- A beginner may start with programming, web development, databases, mobile development, or even cloud technologies depending on their goals. There are multiple possible starting points, but understanding how software works is the key first step.

### Simple Explanation
Top-p 0.5 → Controlled but flexible answers.
Top-p 1 → Broadest and most inclusive output.


### 3. Record how the style, randomness, and focus of responses change.
After I compare the responses of the Model based on different parameter, the following were my observation.
### Respones with Temperature 0.9 and 0.5
-  I observed that the AI reply With reference to temperature 0.9, is broader, more expressive, less focused and has high randomness. Also, It gives more detailed explanations and ideas. 
while, with reference to temperature 0.2, it gives a low randomness, shorter, direct, focused  and less detailed response.

### Responses with reference top-p 0.5 and top-p 1
- Futhermore, I noticed that with reference to top-p 0.5, the Model's reply is quite selective, brief, focused and it includes only the most relevant points while Its response at top-p 1 is more elabrate, open, detailed explanation and has more ideas.
