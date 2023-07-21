1. **What are the course objectives?**

    Upon completing this course, students should be able to:

    *   Recognize the inherent and accidental complexities involved with developing pattern-/object-oriented and generic programs using C++.

    *   Understand how pattern-oriented software architecture and framework techniques can and cannot help to alleviate these complexities.

    *   Be fluent in the use of C++ object-oriented and general programming mechanisms.

    *   Apply patterns and frameworks to develop reusable and resilient programs using C++.

    *   Know where to find additional sources of information on how to program C++.

2. **What are your assumptions about--and expectations for--students taking CS 251?**

    This material is intended for self-motivated students who

    *   Know C++, CLion, and Git (or can learn them quickly on their own)
    *   Want to understand both the concepts and practice of developing pattern-/object-oriented and generic programs using C++
    *   Are curious about how C++ compilers and run-time systems are designed and implemented
    *   Are willing/able to carefully read/follow the instructions in the course assignments and announcements.

3. **Can students take this course if they have little/no prior experience programming C++?**

    This course assumes that students are comfortable programming in C++. If you don't have any C++ programming experience you should take CS 2201 first.

4. **What happens if we don't submit our code for instructor review by the deadline?**

    Not having your code available for instructor review adds extra work for the course staff. Therefore, if you don't submit your code by the deadline you will receive 0 for the assignment.

5. **How does the graduate material differ from the undergraduate material?**

    Students taking this course for graduate credit have additional work on each assignment, quiz, and final exam. This additional work will be clearly indicated.

6. **Who is eligible to enroll in this class and access the material?**

    Anyone is welcome to view the [programming assignments](https://github.com/douglascraigschmidt/CS251/tree/master/assignments) and [lecture material](http://www.dre.vanderbilt.edu/~schmidt/cs251#lectures). However, only Vanderbilt students can enroll in this class and access the other material at the course website. 

7. **When will the screencasts and PDF slides of the class lectures be available?**
    The screencasts and PDF slides will be posted by the morning after the class lecture is given (or earlier if time permits). There are many lectures per week, but the lectures aren't always published as screencasts, depending on what is covered that day. In particular, the answers to quizzes and programming assignments aren't posted as screencasts.

8. **What information (if any) is needed at the top of the programming assignment submissions?**

    It is not necessary to include comments at the top of your source code files with your name, email, honor code statement, assignment name, date, etc. since

    *   We're using GitLab, so the course staff know whose code we're reviewing
    *   The Vanderbilt [Honor Code](http://www.vanderbilt.edu/student_handbook/the-honor-system) applies to everything we do in CS 251, as per discussions in the first class.

9. **How should student GitLab accounts be created and structured?**

    Each student should create a single GitLab account and submit the ID to the Google Survey sent via email. The GitLab repository should be structured like the assignment folder [here](https://github.com/douglascraigschmidt/CS251/tree/master/assignments), i.e., there should be a separate directory for each assignment. Failure to follow this structure will prevent the course staff from grading programming assignment submissions.

10. **What is the process for initial submissions and resubmissions of programming assignments?**

    Please see the instructions [here](http://www.dre.vanderbilt.edu/~schmidt/cs251/assignments.html).

11. **Where is the source code described in this course?**

    We've created a GitHub repository for the CS 251 assignments and examples, which you can access [here](https://github.com/douglascraigschmidt/CS251). You can either install/use GitHub to access each folder in the repository (recommended) or you can download it in a single zip file (not recommended). 

12. **How Do I Pull New Assignments from the Instructor Repository onto My Gitlab Repository?**

    The steps to pull changes from the GitHub repository and push those changes to your GitLab repository are as follows (make sure you're in the directory where you have your GitLab repository cloned): 

    * Make sure you have a remote (called skeletons or whatever you want) set up for the GitHub repository 

        `git remote add skeletons git@github.com:douglascraigschmidt/CS251.git`

    * Pull the changes in from the GitHub repository 

        `git pull skeletons master`

    * After you've got the changes, you can push the changes up to your GitLab repository using your origin remote (points to your GitLab repository) 

        `git push origin master`

13. **When are weekly quizzes held and what topics do they cover?**

    Quizzes are held via Brightspace every Friday.  You have a total of 60 consecutive minutes from 10am to 10pm central time to complete each quiz.  Quizzes can cover anything/everything presented in the lectures slides/videos and/or code walkthroughs during that week, as well as anything covered in the programming assignments that have been submitted by the quiz. 

14. **Where should the \*.h files and \*c.pp reside in the assignment folders?**

    Your *.h files should go into the include/ folder and *.cpp files should go into the src/ folder.  

15. **How can we get help on our programming assignments?**

    If you need help on your programming assignments please post questions to the piazza discussion forum. If your question requires the course staff to inspect your source code or project configuration please post the question privately after first pushing your code and project to your GitLab repo. Make sure to indicate which GitLab repo belongs to you so that we can review the right project efficiently. Without this information it's nearly impossible to provide useful feedback. Moreover, no reviews will be provided for code that is not commented and formatted properly, as per [this guidance](https://www.dre.vanderbilt.edu/~schmidt/cs251/commenting-c++.html).

16. **Once I finished the project and pushed everything to GitLab, how can I make sure you can access my GitLab?**

    Make sure to add the course staff as "maintainers" to your GitLab repo and then type in the URL to your GitLab repo and see what's visible there.  If you don't see your code then we can't see your code either. 

17. **When are the final revised submissions due for each programming assignment?**

    The date for the revised version of each assignment will be posted [here](https://github.com/douglascraigschmidt/CS251/wiki/Assignment-Deadlines) after I have reviewed the initial submissions of that assignment and have thus been able to assess how much time will be required for students to address my comments.  Multi-part assignments (e.g., assignment 1a, assignment 1b, etc.) will be graded as a single unit after the final solution for the final part of the assignment has been submitted, so make sure to integrate your solution for the earlier part(s) of the assignment(s) into your solution for the final part of the assignment, along with your (updated) solutions for all previous assignments.  It is not necessary, however, for tests in earlier part(s) of the assignment(s) to work since only the final part will be graded.

    There will be a separate Google submission form for the initial parts of each of these multi-part assignments. However, there will be no Google submission form for the final solution for each assignment. Therefore, you simply need to push your code by the deadline, after which your program will be graded and the score entered in your Brightspace grade book.