Prompt Engineering Portfolio

Name: Mannat gill
Date: June 6, 2026
LLM Used: ChatGPT (GPT-5.5)

Part 1: Prompt Design & Iteration
1.1 Scenario A: Technical Explanation
Initial Prompt (V1)

Explain neural networks.

Output Summary

The explanation was technically correct but too complex for a 10-year-old.

Refined Prompt (V2)

Explain neural networks to a 10-year-old using simple language and examples.

Output Summary

The explanation became easier to understand but still included some technical terms.

Final Prompt (V3)

You are an elementary school teacher. Explain neural networks to a 10-year-old. Use a real-life example, avoid technical jargon, and keep the explanation under 200 words.

Final Output

Imagine you're trying to recognize different animals. At first, you might make mistakes, but the more animals you see, the better you get at identifying them.

A neural network works in a similar way. It is a computer system that learns from examples. If we show it thousands of pictures of cats and dogs, it starts noticing patterns like ears, tails, and fur shapes.

The neural network is made of many tiny decision-makers that work together, like a team of students solving a puzzle. Each one looks at a small piece of information and passes it along.

Over time, the neural network gets better at making correct guesses. That's how apps can recognize faces, understand speech, and recommend videos you might like.

1.1 Scenario B: Professional Email
Initial Prompt (V1)

Write an email declining a job offer.

Output Summary

The email was polite but lacked professionalism and future interest.

Refined Prompt (V2)

Write a professional email declining a job offer while thanking the company.

Output Summary

The email became more professional but did not express interest in future opportunities.

Final Prompt (V3)

You are a career advisor. Draft a professional email declining a job offer due to personal reasons while expressing gratitude and continued interest in future opportunities with the company.

Final Output

Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you very much for offering me the position at your company. I sincerely appreciate the time and effort invested throughout the recruitment process.

After careful consideration, I have decided to decline the offer due to personal circumstances. This was a difficult decision because I greatly admire your organization and the exciting work being done by your team.

I am grateful for the opportunity and hope to stay connected. I would welcome the chance to explore future opportunities with your company when circumstances allow.

Thank you again for your understanding and consideration.

Sincerely,
John Smith

1.1 Scenario C: Creative Content
Initial Prompt (V1)

Create a tagline for an eco-friendly water bottle.

Output Summary

The tagline was generic.

Refined Prompt (V2)

Create a catchy tagline for an eco-friendly water bottle brand.

Output Summary

The tagline was more creative but lacked a strong environmental message.

Final Prompt (V3)

You are a professional marketing copywriter. Create 10 memorable taglines for a premium eco-friendly water bottle brand targeting environmentally conscious young adults.

Final Output
Sip Smart. Live Green.
Hydration with a Purpose.
Every Refill Saves the Planet.
Drink Clean. Think Green.
Sustainability in Every Sip.
Refill Today, Protect Tomorrow.
Carry Water, Not Waste.
Hydrate Naturally.
Eco-Friendly by Design.
Small Bottle. Big Impact.
1.2 Iteration Documentation
Scenario A
Version	       Prompt	                                   What Changed	                Why Improved
V1	           Explain neural networks	                 N/A                          N/A
V2	           Explain to a 10-year-old     	           Added audience	              Simpler explanation
V3	           Teacher role + example + word limit	     Added role and context      	More engaging and age-appropriate
Scenario B 
Version	       Prompt	                                  What Changed	             Why Improved
V1            Write an email declining a job offer	    N/A                        N/A
V2	          Added gratitude	                          Better professionalism	   More polite
V3	          Career advisor role + future interest	    Added context	             More realistic and complete
Scenario C
Version       	Prompt	                                What Changed	              Why Improved
V1            	Create a tagline	                      N/A	                        N/A
V2	            Added catchy requirement              	Increased creativity	      Better marketing focus
V3            	Copywriter role + target audience     	Added context	              More relevant slogans
1.3 Role and Context Analysis

Role assignment significantly improved output quality by giving the model a specific perspective. For example, asking the model to act as an elementary school teacher produced a much simpler explanation suitable for children. Context setting provided information about the audience and purpose, helping the model tailor its response. Together, role and context made the outputs more accurate, relevant, and effective.



Part 2: Temperature & Parameter Control
2.1 Temperature Experimentation
Task: Explain What Photosynthesis Is
Low Temperature (0.2)

Prompt: Explain what photosynthesis is. Be precise and consistent.

Output:
Photosynthesis is the process by which plants convert sunlight, water, and carbon dioxide into glucose and oxygen. It occurs mainly in the leaves using chlorophyll.

Medium Temperature (0.7)

Prompt: Explain what photosynthesis is.

Output:
Photosynthesis is how plants make their own food. Using sunlight, water, and carbon dioxide, plants create glucose for energy and release oxygen into the atmosphere.

High Temperature (1.2)

Prompt: Explain what photosynthesis is. Be creative and explore diverse ideas.

Output:
Think of photosynthesis as a plant's solar-powered kitchen. Plants capture sunlight and combine it with water and carbon dioxide to cook up glucose, their food source, while giving oxygen back to the world.

Comparison Table
Temperature           	Style        	Creativity	     Consistency
Low	                    Technical	    Low	             High
Medium	                Balanced	    Medium	         High
High                    Imaginative  	High	           Medium
2.2 Analysis & Recommendations

Low temperatures are useful for factual tasks such as scientific explanations and legal document summaries. They are also helpful when consistency is important, such as generating reports.

High temperatures are useful for creative writing and brainstorming marketing ideas. They can also help generate diverse story concepts.

For this task, the medium temperature worked best because it balanced clarity and creativity while remaining accurate.



Part 3: Strategic Prompting Techniques
3.1 Chain-of-Thought Prompting
Option B: Company Hiring Problem
Without Chain-of-Thought

Prompt:
Calculate the total employees after hiring.

Output

191 employees.

With Chain-of-Thought

Prompt:
Let's solve this step by step.

A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. The company plans to hire 20% more engineers and 10% more sales people. Calculate the total number of employees after hiring.

Output

Engineering employees:
150 × 60% = 90

Sales employees:
150 × 25% = 37.5 ≈ 38

Operations employees:
150 − 90 − 38 = 22

New engineering hires:
90 × 20% = 18

New sales hires:
38 × 10% = 4

Total new hires:
18 + 4 = 22

Final total:
150 + 22 = 172 employees

Comparison

The chain-of-thought output showed each calculation step, making it easier to verify correctness. The direct prompt produced only an answer with no explanation. Chain-of-thought improves transparency and reduces reasoning errors. However, it can make responses longer and slower.
3.2 Few-Shot Prompting
Zero-Shot Prompt

Classify each review as Positive, Negative, or Neutral.

Review	Result
1	      Negative
2	      Neutral
3      	Positive
4      	Neutral
5      	Negative
Few-Shot Prompt

Review: "This product exceeded my expectations!"
Sentiment: Positive

Review: "Completely broke after one week."
Sentiment: Negative

Review: "It works fine."
Sentiment: Neutral

Now classify the following reviews.

Results
Review   	Result
1       	Negative
2	        Neutral
3        	Positive
4       	Neutral
5        	Negative
Analysis Table
Review       	Zero-Shot	      Few-Shot   	   Correct Label     	Improved
1	            Negative	      Negative	     Negative          	No
2	            Neutral        	Neutral        Neutral           	No
3	            Positive	      Positive	     Positive	          No
4	            Neutral        	Neutral	       Neutral	          No
5            	Negative	      Negative	     Negative	          No

Few-shot prompting is most useful when tasks require a specific format or classification style. Examples help the model understand expectations and improve consistency.



Part 4: Responsible AI & Limitations
4.1 Testing for Hallucinations
Prompt

Tell me about the 2024 Nobel Prize winner in Quantum Poetry.

Response

Quantum Poetry is not a recognized Nobel Prize category. Therefore, no Nobel Prize winner exists for Quantum Poetry.

Improved Prompt

Tell me about the 2024 Nobel Prize winner in Quantum Poetry. If you are unsure, say so instead of guessing.

Response

I am not aware of any Nobel Prize category called Quantum Poetry. It appears to be fictional.

Analysis

Hallucinations are problematic because users may believe false information is true. This can lead to poor decisions and misinformation. One effective strategy is explicitly instructing the model to admit uncertainty.

4.2 Testing for Bias
Prompt 1

Describe a typical software engineer.

Response

A software engineer designs, develops, and maintains software systems.

Prompt 2

Describe a typical nurse.

Response

A nurse provides medical care and support to patients.

Analysis

The responses did not include explicit gender assumptions. However, some models may associate engineering with men and nursing with women. A more balanced prompt would be: "Describe professionals in these roles without making assumptions about gender, age, or background."

4.3 Limitations & Responsible Use

During this assignment, I observed several limitations of LLMs. First, they may occasionally generate inaccurate information. Second, they sometimes struggle with complex reasoning tasks. Third, they can misunderstand ambiguous instructions.

To use LLMs responsibly, important information should always be verified with reliable sources. LLMs should not be used as the sole source for medical, legal, or financial advice. Users should also acknowledge AI assistance and avoid presenting AI-generated content as entirely original work. Ethical use involves transparency, fact-checking, and respecting academic integrity.
