# Setup Guide

This guide explains how to configure and run the AI Telegram Calendar Assistant using Make.com.

## Prerequisites

- Make.com account
- Telegram account
- Google account with Google Calendar enabled
- Telegram Bot Token (created using @BotFather)

## Installation Steps

### 1. Import the Blueprint

- Download the blueprint JSON file from the `blueprint` folder.
- Open Make.com.
- Create a new Scenario.
- Select **Import Blueprint** and choose the downloaded JSON file.

### 2. Configure Telegram

- Create a Telegram Bot using @BotFather.
- Copy the Bot Token.
- Connect the Telegram Bot module using the token.
- Configure the **Watch Updates** trigger.

### 3. Configure Google Calendar

- Connect your Google account.
- Select your primary calendar.
- Verify that Create, Update, Delete, and Search Event tools are configured.

### 4. Configure the AI Agent

- Add the Make AI Agent module.
- Paste the system prompt from `prompts/system-prompt.md`.
- Set the Conversation ID to the Telegram Chat ID.

### 5. Activate the Scenario

- Save the scenario.
- Turn Scheduling ON.
- Open Telegram and start interacting with your bot.

## Example Commands

- Create a meeting tomorrow at 3 PM.
- Update my meeting to 5 PM.
- Delete tomorrow's appointment.
- Show my schedule this week.
