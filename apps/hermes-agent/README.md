# Hermes Agent

Hermes Agent is an assistant that does things instead of only talking. It keeps a memory between chats, runs commands in its own space and can work while you are away.

## First start

1. Connect an AI service, for example OpenRouter or OpenAI, with your own key. The service charges you for what you use.
2. Say what you want done.

## Good to know

- **There is no login, and this app can run commands.** Whoever opens it can use your keys and everything the agent can reach. Keep Harbor's password on, and do not give it a public address.
- It works inside its own container: it does not see this machine's files or your other apps' data. It does reach the internet and your network.
- This package uses the image that Umbrel builds from the project.

## What is kept

- `hermes`: The agent's memory, skills, keys and files.

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://hermesagent.com
- Source code: https://github.com/NousResearch/hermes-agent
- Help: https://github.com/NousResearch/hermes-agent/issues

## Pictures

- The icon is `apps/desktop/assets/appx/StoreLogo.scale-400.png` from [the project's own repository](https://github.com/NousResearch/hermes-agent).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
