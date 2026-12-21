# CS 255 | DriverPass

- [Project One — Business Requirements Document (Word)](DriverPass-Business-Requirements.docx)
- [Project Two — System Design Document (PDF)](DriverPass-System-Design.pdf)

## The client and the project

DriverPass wanted to help students prepare for their DMV exams by combining online practice with time behind the wheel. I designed a web application where students could choose a training package, take practice tests, and schedule driving lessons. The office also needed to handle phone reservations, so students and staff had to see the same schedule.

## What I did well

I think my strongest work was showing what happens when two people try to book the last available car at the same time. In my sequence diagram, the system checks the student, instructor, car, and remaining lesson balance again when it saves the booking. Only one request can succeed. The other person gets a chance to choose another time, and the student keeps the unused lesson. That example gave me a concrete way to explain why the timing of a check matters.

## What I would revise

I would give rescheduling its own sequence diagram. My requirements say students and staff can move a lesson, but my booking diagram leaves an important question open. What happens to the original reservation if someone else takes the new slot first? I would show how to keep the original appointment until the replacement is confirmed and add a test to verify that the change never costs the student an extra lesson.

## How user needs shaped the design

I used the client interview to work through the same task from different perspectives. A student calling the office wants a reservation under their own name. The owner needs to know which employee made the change. I separated the student receiving the lesson from the account that entered the booking. Without that distinction, a student could see the right appointment while the owner had no way to tell who changed it.

## How I would approach a similar project

I start with a task someone needs to complete and write down what could prevent it from working. I use activity diagrams to map the choices a user can make and sequence diagrams to show how the system responds. Next time, I would bring a simple booking prototype to the client review and ask a student and a secretary to reschedule the same lesson in separate walkthroughs. I would use any differences in what they expect to refine the requirements and write acceptance tests before coding.
