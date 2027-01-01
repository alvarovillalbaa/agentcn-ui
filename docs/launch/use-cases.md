# agentcn/ui · Five practical workflows

Follow an agent through a run and pick the right interface for the next decision. These recipes use example data. This HTML exercise illustrates component choices. Explore the linked React demos to try the actual library.

[Installation](../../README.md#get-started) · [Offline exercise](index.html) · [Captioned walkthrough](demo.mp4)

## 1. Approve a change

Place an ApprovalRequest beside the draft and recipient. Use a pending state while the host checks the decision. Verify that declining cannot send the message.

**Try it offline.** Choose **Approve a change** in the exercise and compare **Activity** with **Review**. A draft needs a review surface before delivery.

## 2. Explain a tool call

Show the tool state while the search runs. Follow the completed result with a SourceStack. Check the empty response path before adding retry.

**Try it offline.** Choose **Explain a tool call** in the exercise and compare **Activity** with **Review**. Tie the tool outcome to the documents it returned.

## 3. Resume work

Keep the last durable step in host state. Display its name after an interruption. Check a second resume attempt for duplicate actions.

**Try it offline.** Choose **Resume work** in the exercise and compare **Activity** with **Review**. Separate completed work from the interrupted step.

## 4. Inspect generated work

Show a streaming state while waiting for the result. Mount an ArtifactPanel with the final content. Compare with the partial rendering for stale text.

**Try it offline.** Choose **Inspect generated work** in the exercise and compare **Activity** with **Review**. A completed report deserves its own inspection view.

## 5. Read an evaluation

Display the failed criterion alongside its score and evidence. Use the host policy to determine release eligibility. Exercise a run where the score passes but a required criterion fails.

**Try it offline.** Choose **Read an evaluation** in the exercise and compare **Activity** with **Review**. The missing check determines the next action.

The downloaded JSON records the selected exercise, its inputs and its result. It is an illustration, not an import file for the application.
