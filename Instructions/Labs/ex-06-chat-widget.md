---
lab:
    title: 'Exercise 06 - Configure the live chat widget'
    description: 'Create and configure a live chat channel for Contoso Coffee, including widget appearance, automated messages, pre-conversation survey, and proactive chat. Complete any deferred queue overflow configuration, then test the channel end to end.'
    duration: '50 minutes'
    level: 300
    islab: true
---

# Exercise 06 - Configure the live chat widget

Chat is Contoso Coffee's primary digital support channel. Customers visiting the support portal expect a chat widget that greets them, confirms consent, and collects basic information before connecting them with an agent. In this exercise, you will create the Contoso Chat Widget, customize its appearance, add automated messages, configure a pre-conversation survey, and enable proactive chat so the widget can initiate conversations with customers who are browsing the support pages.

This exercise should take approximately **30** minutes to complete.

## Before you start

You must have completed **Exercise 04**. The **Contoso Chat Workstream** must exist before you create the chat channel.

If you deferred overflow handling in Exercise 04, complete Task 6 after you create the chat channel. You don't need a published conversation orchestration playbook for this exercise - it is currently unavailable for trial environments.

## Task 1 - Create the chat channel

1. In **Copilot Service admin center**, in the left navigation under **Customer support**, select **Channels**.

1. Select **Manage** next to **Chat**. The **Chat channels** page appears.

1. Select **+Add chat channel**.

1. On **Choose a UI version**, keep **Modern** selected and select **Continue**.

1. On the **Widget details** page, enter the following, then select **Next**:
   - **Name**: `Contoso Chat Widget`
   - **Language**: `English - United States`

1. On the **Workstream details** page:
   - Select **Add to existing workstream**
   - Select **Contoso Chat Workstream**

1. Select **Next**.

## Task 2 - Customize the widget appearance

1. On the **Color** page, keep **Brand color** selected and select **Next**.

1. On the **Chat button** page, select your preferred chat button icon, then select **Next**.

1. On the **Header** page, set **Title** to `Contoso Support`, then select **Next**.

1. On the **Intro Page** page, configure the following, then select **Next**:
   - **Greeting title**: `What's brewing?`
   - **Greeting subtitle**: Keep the default, `How can we help you today?`

1. On the **Transcript** page, keep the defaults and select **Next**.

1. On the **Chat widget** page, set **Proactive chat** to **On**, then select **Next**.

1. Confirm that the **Behaviors** page appears. Continue to Task 3.

## Task 3 - Add automated messages

Automated messages are sent to customers automatically when specific events occur during a conversation - for example, when an agent is assigned or when the customer is placed in a queue.

1. Under **Custom automated messages**, select **+Add message**.

1. Configure the first automated message:
   - **Message trigger**: `Agent assigned to conversation`
   - **Automated message**: `Hi, you're connected with a Contoso Coffee support representative. How can I help you today?`

1. Select **Confirm**.

1. Select **+Add message** again to add a second message:
   - **Message trigger**: `Customer is next in line`
   - **Automated message**: `You're next in the queue. We will be with you shortly.`

1. Select **Confirm**.

## Task 4 - Configure the pre-conversation survey

A pre-conversation survey collects information from the customer before the conversation starts. Contoso Coffee requires consent for data collection and collects the customer's first name to personalize the greeting.

1. On the **Behaviors** page, enable the **Pre-conversation survey** toggle.

1. Select **+Add** to add the first survey question and configure it as follows:
   - **Survey question name**: `ContosoConsent`
   - **Question text**: `Contoso Coffee collects demographic data to improve our service. Do you agree to provide basic information?`
   - **Answer type**: `User consent`
   - **Required**: Yes

1. Select **Confirm**.

1. Select **+Add** again to add the second survey question and configure it as follows:
   - **Survey question name**: `FirstName`
   - **Question text**: `What is your first name?`
   - **Answer type**: `Single line`
   - **Required**: Yes

1. Select **Confirm**.

1. Select **Next**.

## Task 5 - Copy the embed snippet

Once saved, the chat widget generates a JavaScript snippet that embeds the widget on any web page.

1. On the **User features** page, review the available features (file attachments, screen sharing). Leave defaults and select **Next**.

1. On the **Notifications** page, leave the default and select **Next**.

1. On the **Review and finish** page, review all configured settings.

1. Select **Create channel**.

1. After the channel is created, locate the **Chat Widget Script** section.

1. Select **Copy** to copy the embed snippet to your clipboard.

    > [!NOTE]
    > In a production deployment, you would paste this snippet into the `<head>` section of your support portal web pages. For this course, you don't need to deploy the widget to a website - you use this snippet in Tasks 8 and 9 to test the channel end to end.

## Task 6 - Complete deferred overflow handling

If you configured and verified the overflow rule in Exercise 04, skip this task and continue to Task 7. Otherwise, use Visual Designer to configure the queue now that the chat channel exists.

> [!NOTE]
> **Contact Center Admin Workspace** and its **Visual Designer** are preview features. The designer edits the same queue configuration as Copilot Service admin center. Saving changes here doesn't require you to publish a conversation orchestration playbook.

1. Return to **Copilot Service admin center**. On the **Home** page, find the **Explore the new Contact Center administrator workspace** card and select **Explore workspace**. The workspace opens in a new browser tab with **Visual Designer** displayed.

1. Locate the **Live Chat** channel tile and expand **Channel instances**.

1. Locate the **Contoso Chat Widget** channel instance tile and expand **Workstreams**.

1. Locate the **Contoso Chat Workstream** tile and expand **Queues** to locate **Contoso Support Queue**.

1. At the top of the designer, select **Edit** next to **Explore**, then select the **Contoso Support Queue** node.

1. In the queue details pane, select **Overflow Handling**. Under **When work items are queued**, select **+Add**.

1. Configure the following condition and action:
   - **Condition**: Waiting time in queue exceeds `5` minutes
   - **Action**: Transfer to a different queue
   - **Destination queue**: Default messaging queue

1. Select **Done editing rule**, then select **Save** to apply the queue changes.

1. Return to **Copilot Service admin center**, open **Customer support** > **Queues** > **Manage** next to **Advanced queues**, and open **Contoso Support Queue**. Refresh the page if needed. Confirm that **Overflow handling** shows the five-minute waiting-time condition and the transfer to **Default messaging queue**.

> [!IMPORTANT]
> If Visual Designer or its condition-action editor isn't available, record the blocker and contact your instructor. Don't create a playbook as a workaround or treat a draft playbook as an active overflow rule. Continue with the remaining chat tasks, but don't mark overflow configuration as complete.

## Task 7 - Open the agent workspace and set your presence

Before testing, you will need two browser windows or tabs:

- **Window 1**: Copilot Service workspace (agent view)
- **Window 2**: The chat widget test page (customer view)

1. Open **Copilot Service workspace** from the application selector.

1. In the top-right corner of the workspace, check your status. Select **Available** from the status options. When your status is Available, you will see a green check mark.

    > [!NOTE]
    > The routing engine only assigns conversations to agents with an available presence status. If you remain offline, conversations will queue but not be assigned.

## Task 8 - Send a test chat conversation

1. Open **Notepad** (or any plain text editor) and paste the embed snippet you copied in Task 5.

1. Select **File** → **Save As**. Set **Save as type** to **All Files**, name the file `test.html`, and save it to your desktop.

1. Open **File Explorer**, navigate to your desktop, and double-click `test.html`, then select the browser to open it. The Contoso chat widget should appear in the corner of the page.

1. The pre-conversation survey appears. Complete it:
   - **Consent question**: Accept
   - **First name**: `Alex`
   - Select **Submit**.

1. Type the following message in the chat window: `I need help with my Contoso coffee machine. The LCD screen is blank.`

1. Submit the message.

## Task 9 - Accept the conversation in the agent workspace

1. Switch back to the **Copilot Service workspace** tab.

1. A notification should appear indicating a new incoming conversation. Select **Accept**.

    > [!NOTE]
    > If no notification appears after 30 seconds, verify that your presence is set to **Available** and that your administrator account is a member of **Contoso Support Queue**. Check the queue membership in **Copilot Service admin center** > **Queues** > **Contoso Support Queue**.

1. The conversation opens in a new session. In the communication panel, you can see the customer's message. (If it didn't open automatically, select **My work items (1)** from the left-hand pane, and select the **Visitor 1** work item.)

1. Review the **Conversation details** panel - confirm the customer's name (Alex) is populated from the pre-conversation survey response.

1. Type a reply: `Hi Alex, I can help you with that. Let me look into your LCD screen issue.`

1. Send the reply and confirm it appears in the chat window on the test page.

1. Type a closing message to Alex: `I've looked into the LCD screen issue. Try holding the power button for 10 seconds to reset the display. If the problem persists, please contact us again and we'll arrange a replacement.`

1. Send the message and confirm it appears on the test page.

1. On the test page, type a reply as Alex: `That worked, thank you!`

1. Back in the Copilot Service workspace, in the text box, select **Select text from a list of replies** (this appears as a speech bubble with a lightning bolt).

1. From the list of **Quick replies**, select **Have I answered all of your questions today?** and select the **Send** icon.

1. As Alex, in the widget, reply `Yes.`

1. Go back to the **Copilot Service workspace** and end the test conversation by selecting **End** in the communication panel.

1. A conversation summary will appear, generated by Copilot. Ensure the summary matches what you expect.

1. On the **Visitor 1** session tab at the top of the workspace, select the **Close** (X) icon to close the session.

## Verification

This exercise is complete when:

- **Contoso Chat Widget** appears in the chat channels list and is linked to **Contoso Chat Workstream**
- The widget uses **Brand color**, the header title is **Contoso Support**, and the greeting title is **What's brewing?**
- Two automated messages are configured (agent assigned and customer next in line)
- The pre-conversation survey includes a consent question and a first name question
- Proactive chat is enabled
- **Contoso Support Queue** shows an overflow rule that transfers conversations to **Default messaging queue** after five minutes in the queue; if the editor is unavailable, you recorded the blocker for your instructor instead of marking overflow configuration complete
- A test chat conversation successfully reached the **Copilot Service workspace** as an incoming notification
- The conversation was routed to **Contoso Support Queue**
- You were able to accept, reply, and close the conversation
