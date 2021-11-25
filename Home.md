## Pitch
Teachers do not just **present** lessons, they use feedback from the class and individual students to tailor the experience. Getting that feedback isn't easy. Tools exist, but some are too rigid, or require too much ceremony, or don't give real-time insight.

The goal of Feedblink is to enable "_feedback in a blink_". Teachers can pose a question or task. Then, Student input, ranging from Yes/No, to (A,B,C,D,E), to Thumbs Up/Down, to small blocks of text -- will all pushed to the teacher/presenter live as it happens. And the teacher can respond to that feedback in the aggregate or at an individual student level.
  

## Scenario
TimC: When I was teaching at "CatFoot" High School, I might ask a question and expect all students to answer, but getting the feedback was difficult. I would roam around the room, but tracking what I saw was hard for me. I could see the trees (students), but not the forest (class), or with a "show of hands" I'd see the forest but not the trees. (forest == class, trees == individual students)

Virtual classes and training make it even harder to get feedback. Many “survey” and "poll" type tools exist, but many require upfront prep, or rigid pre-built answers, or they use a chat-like stream that combines all answers which are impossible to manage with 30+ students. 

Here are a few example questions, I might have asked:
* “Research and define the term ‘function’ in your own words."
* “Write a list of as many <characteristics, benefits, problems> of <thing>. I'll give you 3 minutes.” 
* "What is the output of the function I'm showing on the board / slide / screen?"
* “Write a function that takes a String and returns the reverse of it… you’ve got 5 min.” 

As a Teacher, I'd circulate the room to see how students are progressing, but it is difficult to quantify progress, know when to move to discussion, who to pick to discuss answers, and then how to record results, before finally broadcasting "the answer" and moving on. 

It would be easier if Teachers could see **every** student answer, as they evolve, in real-time, in a Grid.

Benefits:
* Teacher could see who is working and who is not.  
* Teacher could mark “good” answers — Student display shows a Smiley Face, or perhaps a "Almost there! Add some more detail." icon & canned message.  
* Students could lock in their answers by clicking a “DONE” button. 
* Teacher dashboard would show individual Grid blocks as “done”, and a graph of % Done and Not-Done

Teacher should also be able to broadcast a question or “the answer”. Students should be able to ask a Question, and Teacher could review/approve and publish on a shared list that all Students see, so the same Q isn’t asked 15x!

## Tech Stack

The core features all sound like **chat**, with one “room” per student, plus a shared broadcast-by-teacher-only room. 
There are more interactions and features, but the key challenge is figuring out how the scenarios fit into the WebSocket model, with endpoints, and topics, and queues, and user-specific replies. 

What does the data model look like? 



