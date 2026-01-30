Markdown
# RESTful API Activity-[Ian Simon Francis M. Rey]
## Best Practices Implementation
**1. Environment Variables:**
    - Why did we put 'BASE_URI' in '.env' instead of hardcoding it?
    - Answer: To avoid repetitions. It is more efficient to declare '.env' instead of retyping.


**2. Resource Modeling:**
    - Why did we use plural nouns (e.g., '/dishes') for our routes?
    - Answer: For variable distinctions, because '/dishes' and '/dish' are different parameters.


**3. Status Codes:**
    - When do we use '201 Created' vs '200 OK' ?
    - Why is it important to return '404' instead of just an empty array or a generic error ?
    - Answer: We use '201 Created' when a document is created, while we use '200 OK' when the response is a success. It is important to return '404' to 


**4. Testing:**
    - ![alt text](get-request.png)

GitHub Link 
    - https://github.com/reycicsit/Web_Tech_2