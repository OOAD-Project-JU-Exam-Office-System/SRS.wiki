# Functional Requirements:


As an exam committee chairman, I want to schedule exams.

Confirmation:

    1. Email Confirmation: Send an email with exam details (date, time, duration) to the Exam Controller.
    2. Venue & Resources: Confirm exam location and provide technical requirements if applicable.



As an exam committee chairman I want to provide exam dates.

Confirmation:

    1. Date Announcement: Notify students via email about upcoming exam dates.
    2. Clear Schedule: Ensure clarity on exam dates to avoid confusion.
    3. Feedback Opportunity: Allow a window for feedback or concerns on proposed dates.



As an exam committee chairman, an  exam controller and a student, I want to authenticate myself and redirect to the website.

Confirmation:

  A)Registration:

    1. Only institutional mail is required to create an account.
    2. Check if the account already exists while creating an account.
    3. More than one account can’t be created using the provided institutional mail by the university (The system will show an error message if such happens).  
  B)Login:

    1. The system will show an error message if the email or password is incorrect.
    2. After successful login, the user will be redirected to the homepage of the website.
  C)Delete Account:

    1. Accounts of graduate students will be deactivated.
    2. Accounts of expelled students will be deactivated.



As an exam controller, I want to publish exam results.

Confirmation:

    1. Exam controller will prepare and finalize exam results using the system.
    2. Exam controller will verify the result's accuracy and integrity.
    3. Exam controller will determine the result publication date.
    4. Exam controller will publish results online or through official channels using the system.


As an exam controller, I want to manage exam materials.

Confirmation: 

    1. Exam controller will provide admit cards to the valid student for the examination.
    2. Exam controller will provide an answer paper sheet to the valid student for the examination.
    3. If a student is valid but didn't register for the exam then wait an extra fixed period of time for him to register and then give him the admit card.


As an exam controller, I want to track student's attendance during exam.

Confirmation:

    1. Exam controller will send an officer from the exam office with an attendance sheet to track each student's attendance.
    2. If any student doesn't participate in the exam, he will be considered as absent.
    3. In the attendance sheet students will provide their subject's course code, answer script's number and exam time so that if a student provides the wrong exam roll in the exam script exam controller can detect that and solve the problem.


As a student, I want to register for upcoming exams, so that I can participate in the exams and earn my grades.

Confirmation:

    1. The system should display a list of available exams with their details, including date, time, and subject.
    2. Each exam should have a registration button that allows me to register for that specific exam.
    3. When I click on the registration button for an exam, the system should confirm my registration and provide a confirmation message.
    4. If the exam registration deadline has passed, the system should not allow me to register for that exam.
    5. Once I am successfully registered for an exam, the system should send me a confirmation email containing the exam details.


As an Exam Controller, I want to publish exam results after they have been evaluated, so that students can know their performance and progress.

Confirmation:

    1. The system should provide a secure login for the exam controller to access the exam result publication feature.
    2. Upon logging in, the system should display a list of completed exams that are ready for result publication.
    3. For each completed exam, there should be an option to input and submit student results, including marks or grades.
    4. After submitting results, the system should provide a confirmation that the results have been successfully recorded.
    5. Once all results for an exam have been submitted, the system should allow the Exam Controller to finalize and publish the results.





