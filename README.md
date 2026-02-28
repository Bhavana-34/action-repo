# action-repo

This repository is used to trigger GitHub webhook events (Push, Pull Request, Merge) which are captured by the **webhook-repo** Flask application.

## Purpose
Any push, pull request, or merge action on this repo will fire a webhook to the registered endpoint.

## How to use
1. Clone this repo
2. Make changes and push to trigger a PUSH event
3. Create a pull request to trigger a PULL_REQUEST event
4. Merge the pull request to trigger a MERGE event

## Webhook Setup
See webhook-repo README for setup instructions.