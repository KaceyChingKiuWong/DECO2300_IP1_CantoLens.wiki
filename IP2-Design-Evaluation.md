# Iteration 
1. First Design Brief <br>
My initial concept aiming to promote Cantonese which is different from Traditional Chinese and Mandarin, inspired by Duolingo and focusing on the object recognition (suppose user points the VR camera at real-world objects and the app will overlay a floating label above the objects)
Below is the challenges I faced:<br><br>
A, Too complicated to build a database -> Technology-driven<br>
B, Risky in error occurs when app cannot recognise objects/ objects did not appear in database<br>

##  Feedback from tutor
2. Feedback and refinement<br>
From the feedback of Design Report 1 and the testing studio, here is some issue noticed: <br>
- Scope inflation:<br>
Object recognition and AI detection were beyond the scope of the course. The tutor emphasized the *XR interactive experience* rather than the backend technical implementation.<br>
- Gestures were too general:<br>
My initial proposals for pinching and swiping were too general and not specific enough for the XR environment. Feedback indicated the need to anchor each gesture in a specific spatial and physical context (e.g., mid-air pinching vs. VR controller triggers)<br>
- Writing ambiguity:<br>
I initially only mentioned "tracing strokes" but didn't explain how this would be supported in VR—whether it would be with a controller stylus, freehand gestures, or a writing surface? This raised questions about feasibility.<br>

Based on these reflections, I began to narrow the scope of my design, focusing on interactions that could be directly tested in Unity and MetaQuest<br>

<br>
Here is the iteration based on the feedbacks and suggestions:<br>
- Object recognition is not performed; several "vocabulary labels" (e.g., table, book, chair) are already placed in the scene. The course focuses on XR interactive experiences, not computer vision technology, which is the right approach.<br>
- Goal: To provide users with a high-level experience of the overall concept (see label → zoom → play audio → practice strokes → save). This is a horizontal prototype <br>
- Interactions: <br>
1. Raycast to label → play audio (spatial audio)<br>
2. Trigger/Pinch → zoom in/out label<br>
3. Use controller as pen → trace on the whiteboard following the stroke order animation<br>
4. Click the "+" icon → the label will fly to the Library area on the right<br>
<br>

# Testing Plan
1) Pitch<br>
This project reimagines a vocabulary learning app in XR, letting users interact with floating labels spatially instead of flat screens. Users can point to a word label, zoom it for clarity, hear its pronunciation in spatial audio, and practise stroke order on a nearby writing board. The prototype focuses on embodied interactions (raycast, zoom, handwriting) that communicate the core experience without computer-vision recognition.<br>

2) Testing Objective<br>
- Is it easy to discover using Raycast/Trigger to play pronunciations and scale labels (Discoverability & Clarity)<br>
- Is Stroke tracing natural, easy to follow, and not tiring (Usability & Physical Load)<br>
- Does the user understand that pressing "+" adds the item to the library (Discoverability)<br>

3) Methodology<br>
- Think-aloud + task-based, approximately 5 minutes per person<br>
≥ 5 students to be tested during studio section <br>
- Record: completion time, successes/errors, Likert (ease of use/clarity/satisfaction), and open-ended comments (using a mixed method of observation and questionnaires) <br>

4) Prototype Description/Requirements<br>
- The scene should contain 3-5 vocabulary labels (table/book/chair, etc.) with pronunciation, zooming, and bookmarking capabilities. Also there should be a "Stroke Whiteboard" next to it.<br>
- Actions: Point → Play sound, Trigger/Pinch → Zoom, Press + → Move to the right Library, Press the main trigger to trace red on the whiteboard.<br>
- Requirements: Stable and runnable, tasks are complete, and a "visually complete" prototype<br>

5) Data Collection<br>
- Quantitative: Time required to complete each task, success rate, number of errors, and ask (1–5) questions: Ease of use/clarity/satisfaction.
- Qualitative: Think-aloud key sentences, observations (stuck points, hesitation), and "One thing you most want to change."<br>

6) Testing Setup<br>
- Venue: Studio and speaking <br>
- Preparation: Prototype build, A4 task cards, results sheet, and screen capture <br>

7) Testing Process (5 minutes/person)<br>
- 30sec instructions (no specific instructions): "Please play the pronunciation in the most natural way, zoom in and read, trace the first stroke on the whiteboard, and finally save the vocabulary.<br>
- Task sequence: ① Play → ② Zoom → ③ Trace → ④ Save <br>
- Closing 30 seconds: 3 Likert responses + 1 open-ended "One thing I'd like to change" response<br>

## Testing Focus and Learning Objectives

My original testing plan aimed to measure "recognition accuracy and speed," but this deviated from the course's main focus. The new testing plan focused on:<br>
- Discoverability:<br> 
Can users intuitively find how to play audio and zoom in on labels?<br>
- Clarity:<br>
Is the stroke tracing clear and engaging?<br>
- Usability:<br>
Do users understand that clicking the "+" icon means saving a word?<br>

## Reflection

- From Abstract to Embodied:<br>
I moved from simply describing functionality ("object recognition + swiping") to concrete, embodied XR interactions (controllers, space, gestures)<br>
- From Technical Realism to Experience Focus:<br>
Removing the backend AI allowed me to focus on the actions learners actually perform in VR—pointing, zooming, listening, writing—rather than what the system could automatically detect.<br>
- Paper → Digital Prototype:<br>
Paper testing revealed assumptions and gaps<br>
IP1 translated these reflections into a workable digital prototype in Unity for peer testing<br>
- Horizontal Completeness:<br>
IP1 moved beyond a single feature and demonstrated the complete flow (label → zoom → audio → trace → save), allowing evaluators to gain an impression of the overall experience<br>


