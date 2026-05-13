Break Eternity supports automatic deployment to GitHub Pages.
You can update either on each commit or when you run the workflow.

Here is what you need to do to enable it:
1. Go to your GitHub repo.
2. Go to "Actions".
3. Click on "I understand my workflows, go ahead and enable them". If you don't see this, you can skip this step.
<img width="690" height="301" alt="image" src="https://github.com/user-attachments/assets/13a10342-9650-487b-8903-18d9b4be6bbb" />

4. Go to "Settings".
5. On the left, click on "Actions", then in the dropdown select "General".
6. Scroll down until you see "Workflow Permissions".
7. Click "Read and write permissions" and save.
<img width="770" height="210" alt="image" src="https://github.com/user-attachments/assets/0d243e22-3391-4d00-807e-17b9d37a300f" />

8. By default, the workflow will deploy on each commit. To disable that, remove these three lines from the `.github/workflows/deploy.yml` file:
<img width="221" height="113" alt="image" src="https://github.com/user-attachments/assets/c501fb25-b793-4598-9e72-b795217de49c" />

* If you want to run the workflow manually, go to the "Manual deployment" page for instructions on how to run the workflow and come back here once you've ran it at least once.

* If not, push a commit.

9. After a while, a `gh-pages` branch should be created.
<img width="309" height="113" alt="image" src="https://github.com/user-attachments/assets/4d65e27e-a975-4da0-9e83-1ccf38d5f601" />


10. Go to "Settings".
11. On the left, click on "Pages".
12. Under "Build and deployment", change "Source" to "Deploy from a branch", change "Branch" to "gh-pages" and save.
<img width="718" height="233" alt="image" src="https://github.com/user-attachments/assets/63b988ef-381c-4969-81f6-e75dc7c215db" />


This will begin the first deployment of your mod!