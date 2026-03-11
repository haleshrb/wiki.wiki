




# Amazon SES + SNS Setup for Bounce & Spam Complaint Tracking
## This document explains how to configure Amazon Simple Email Service (SES) with Amazon Simple Notification Service (SNS) to track email bounces and spam complaints.

Services Used
Service	Purpose
Amazon SES	Sending emails
Amazon SNS	Receiving bounce and complaint notifications

## 1. Create SNS Topics

Login to the AWS Console.

Navigate to:

Amazon SNS → Topics

Create the following SNS topics.

Topic Name	Description
ses-bounce	Receives email bounce notifications
ses-complaints	Receives spam complaint notifications

Example:

ses-bounce
ses-complaints
##  2. Create SNS Subscriptions

Open the SNS topic:

SNS → Topics → ses-bounce

Click Create subscription.

Configure the subscription as follows.

Field	Value
Protocol	Email
Endpoint	[halesh@shoppre.com](mailto:halesh@shoppre.com)

Click Create subscription.

Repeat the same process for the second topic:

ses-complaints
Important

AWS will send a subscription confirmation email.

You must click the confirmation link to activate the subscription.

##  3. Configure SES Identity Notifications

Open the Amazon SES Console.

Navigate to:

Amazon SES → Verified Identities

Select your verified domain.

Example:

shoppre.com

Scroll to the Notifications section.

Configure the following:

Event Type	SNS Topic
Bounce feedback	ses-bounce
Complaint feedback	ses-complaints

Leave Delivery notifications empty.

Enable the option:

Include original email headers

Click Save changes.

##  4. Email Event Flow

The following diagram explains the event flow.

Sendy Campaign System
        │
        ▼
Amazon SES sends email
        │
        ▼
Recipient Mailbox
(Gmail / Yahoo / Outlook)
        │
        ▼
Bounce or Spam Complaint
        │
        ▼
Amazon SES detects the event
        │
        ▼
SNS Topic receives notification
        │
        ▼
SNS sends notification email
##  5. Example Spam Complaint Notification

If a recipient clicks Report Spam, Amazon SES sends a complaint notification through SNS.

Example message:

{
 "notificationType":"Complaint",
 "complaint":{
   "complainedRecipients":[
      {
        "emailAddress":"customer@example.com"
      }
   ]
 }
}

Important field:

complainedRecipients.emailAddress

This email address represents the recipient who reported the email as spam.

##  6. Example Bounce Notification

Example bounce notification:

{
 "notificationType":"Bounce",
 "bounce":{
   "bounceType":"Permanent",
   "bouncedRecipients":[
      {
        "emailAddress":"user@example.com"
      }
   ]
 }
}

Meaning:

The email address is invalid

The address should be removed from the mailing list

## 7. Handling Bounce and Complaint Events

Your campaign system should update subscriber status when events occur.

Bounce Handling
status = bounced
unsubscribe = true
Spam Complaint Handling
status = spam_complaint
unsubscribe = true

This prevents sending emails to the same address again.

##  8. SES Sending Limits

Amazon SES monitors sender reputation.

Recommended thresholds:

Metric	Recommended Limit
Bounce Rate	< 5%
Complaint Rate	< 0.1%

If these limits are exceeded, Amazon SES may restrict or pause email sending.

##  9. Testing the Configuration

Amazon SES provides Mailbox Simulator addresses for testing.

Test Type	Address
Bounce Test	bounce@simulator.amazonses.com

Complaint Test	complaint@simulator.amazonses.com

Sending test emails to these addresses will trigger SNS notifications.

Final Architecture
Sendy Campaign
      │
      ▼
Amazon SES
      │
      ▼
Bounce / Spam Complaint Event
      │
      ▼
SNS Topic
      │
      ▼
Notification Email
      │
      ▼
Subscriber removed from mailing list

✅ Setup Complete

Your Amazon SES account will now receive bounce and spam complaint notifications via SNS.