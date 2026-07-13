# Architecture

## Overview

The project uses Make.com to connect Telegram with Google Calendar through an AI Agent.

## Workflow

```
User
 │
 ▼
Telegram
 │
 ▼
Telegram Watch Updates
 │
 ▼
Make AI Agent
 │
 ├──────────────┬──────────────┬──────────────┐
 ▼              ▼              ▼              ▼
Create Event  Update Event  Delete Event  Search Events
 │              │              │              │
 └──────────────┴──────────────┴──────────────┘
                    │
                    ▼
             Google Calendar
                    │
                    ▼
           Telegram Reply Module
                    │
                    ▼
                  User
```

## Components

### Telegram Bot
Receives user messages and sends AI-generated responses.

### Make AI Agent
Understands user intent, processes natural language, and selects the appropriate calendar action.

### Google Calendar
Stores and manages calendar events.

### Conversation Memory
Uses the Telegram Chat ID as the Conversation ID to maintain context across multiple messages.

## Technologies

- Make.com
- Make AI Agents
- Telegram Bot API
- Google Calendar API
- OpenAI / Make AI Provider
