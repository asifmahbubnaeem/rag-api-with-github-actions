
# Automate Testing with GitHub Actions

**Project Link:** [View Project](http://learn.nextwork.org/projects/ai-devops-githubactions)

**Author:** asif naeem  
**Email:** asifnaim0123@gmail.com


## Introducing Today's Project!

In this project, I will demonstrate how to use Github actions to automate a workflow on our RAG API. The workflow we are automating is about testing the performance of our RAG API in terms of semantic meaning (and catch any semantic regression).  I'm doing this project to learn and apply the Github actions and use it to test our RAG API.

### Key services and concepts

Services I used were Github Actions, ollama, Fast API and uvicorn,  RAG API and automated a testing workflow as part of the CI pipeline. Key concepts I learnt include CI/CD, RAG testing, semantic regression and non-deterministic tests.

### Challenges and wins

This project took me approximately two hours to  complete. The most challenging part was understanding, spotting and fixing non deterministic tests. It was most rewarding to see multiple files work for our knowledge base.

### Why I did this project

I did this project because I wanted to learn how Github Actions work and ways we can test a RAG API. One thing I'll apply from this is the concept of semantic regression - there are so many use casesand it will be intersting to see how different industries do this.

---

## Setting Up Your RAG API

I'm setting up my RAG API which is an AI powered API that answers question by Retriving relevant information from a knowledge base we build, then Augmenting and generating a n answer with the help of LLM. We need to setup this RAG API before we build our Github Actions workflow  because our workflow will be about automating testing and deploying this application - this will need to work before any automation/testing/deployment happens.

### Local API verification

I tested my RAG API by running it locally, then querying it about Kubernetes and seeing if it provides a proper response about Kubernetes. The API responded with a paragraph   containing a description of Kubernetes we added to our knowledge base. This confirms that our RAG API is capable of retriving , augmenting and generating a response.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/ai-devops-githubactions_i9j0k1l2)

---

## Initializing Git and Pushing to GitHub

I'm initializing git repository. Git is a version control system that lets us track changes to our code. We need this because it let us revert to earlier versions and work on features without breaking our main code.

### Git initialization and first commit

I initialized Git by running the command git init. A commit is a checkpoint or a version of our code that we've written into Git history. The .gitignore file helps by making sure unnecessary files don't get included in our git history.

### Pushing to GitHub for CI/CD

Pushing to GitHub means making our code available in Github repository. The benefits include having a backup of our code onlinem being able to make our code public so we can collaborate with others, This enables CI/CD because we can not use Github actions!

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/ai-devops-githubactions_y5z6a7b8)

---

## Creating Semantic Tests

In this step, I'm creating semantic tests. Semantic tests check for  the MEANING of the answers that our RAG API system returns us. These tests are different from unit tests because we are testing data quality, not code correctness!

### Non-deterministic output observation

When I ran the query multiple times, I noticed that our RAG API responses are varying each time - even if our knowledge base is missing a keyword ("orchestration").  Our LLM can still generate that answer in its responses. This is a problem because the results of semantic testing also become random - it could be failing or succeding based on our knowledge base or  because of our LLm. For CI/CD to work reliably, we need we need deterministic outputs i.e. outputs that give us clear colnclusions. 

---

## Adding Mock LLM Mode

I'm adding mock LLM mode to our RAG API. A  mock LLM mode flag allows our API to work in two different modes i.e. with mock LLM mode on/off. This mode will solve the non-deterministic problem by making the RAG API just return the retrived context BEFORE passing any info to an LLM to generate a response. This gives us clarity that if the RAG API fails to retrive the words "orchestration" and/or "containers" then it's because of our knowledge base - not because of our API.

### How mock mode solves the problem

### Mock LLM mode for CI testing

Mock LLM mode returns the retrieved text directly, which makes tests deterministic. Without mock mode, tests would be non-deterministic. For automated CI, we need deterministic tests.

---

## Creating GitHub Actions Workflow

I'm creating a GitHub Actions workflow workflow that automates our semantic testing! A Github Actions workflow is a YAML file describing what to do (like install python, run tests) and Github runs it automatically on their servers whenever code changes. The workflow automates testing by running the test cases When I push code, it will automatically trigger the test run based on the instrctions we have defined.

### Workflow automation and CI testing

I created the workflow file under .github/workflows in ci.yml file. I pushed it using git push command. Once on GitHub, the workflow will trigger the test run and other actions based on the trigger defined in the ci.yml file.

---

## Testing Data Quality

I'm triggering the CI workflow by pushing code to repository. The workflow will test our quality of our knowldege base. I expect it to fail because I have run it with mock LLM and removed the "orchestration" from the KB to fail the test case that checks if "orchetration" is present or not.
In this step, we are testing our Github Actions workflow. Semantic regression means a degradation of the quality of our RAG API's response. CI will catch this by testing the quality of the information in our knowledge base.

### Data quality and CI protection

Semantic regression means degradation of the quality of our RAG system's responses. CI caught this by running semantic tests. In production, this prevents semantic regression reaching our users and impacting the app experience.
The missing keyword was "orchestration". The semantic test failed because of missing this word. Without CI, this degraded content would have been missed.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/ai-devops-githubactions_i1j2k3l4)

---

## Testing Another Data Quality Issue

### Data quality and CI protection

---

## Scaling with Multiple Documents

I'm restructuring the project extension , we are restructuring our knowledge base to include multiple documents, not just one. The new folder structure supports to handle multiple files. This approach scales better because it creates a repository of documents, instead of relying on a single file. This way our API now can have multiple files as knowledge base.

### Docs folder structure and CI scaling

The docs folder organizes files by putting all the knowledge base files under the same folder. The embed_docs.py script handles all the files in under docs folder. CI validated all documents automatically and found the missing maximus word. This structure supports growth by multiple files/documents as knowledge base and test our RAG API on multiple domains.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/ai-devops-githubactions_g5h6i7j8)

---

---
