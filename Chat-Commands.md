# Overview

The bot provides a diverse range of commands classified into three types:

- **OpenAI Commands:** 
    Commands that utilize the OpenAI API.

- **TextGenerationWebUI Commands:**
    Commands that utilize TextGenerationWebUI API.

- **Other Commands:**
    Commands that are not associated with any LLM provider.

Users have the flexibility to enable or disable specific providers, with OpenAI commands being enabled by default.

# Chat System Basics 

In this community, chats are divided into two main categories: **Global** and **Private**.

- **Global Chats** (`!cgpt`, `!chat` & `!gc`): 🌍 These are accessible to all users on the server. It's the go-to spot for sharing thoughts, engaging in discussions, and having a good time together.

- **Private Chats** (`!pc`, `!pcc` & `!gpc`): 🤫 These are your personal zone where you can have uninterrupted conversations. Keep in mind, though, that even though it's private, others might still see it. 👀

Each user has their private chat tied to their profile. This means that you can effortlessly switch between different LLM Providers. While this feature might not always be in high demand, it's there for your convenience.

Just like private chats, there's only one global chat available. Whatever LLM provider you want to interact with, you can easily switch between using the respective commands. Jump in, share your thoughts, and enjoy the conversations! 🎉🚀

# OpenAI Model Usage Reference

| Command | Model               |
|---------|---------------------|
| !gpt3   | gpt-3.5-turbo-1106  |
| !gpt4   | gpt-4-1106-preview  |
| !gpt4l  | gpt-4               |
| !cgpt   | gpt-3.5-turbo-1106  |
| !pc     | gpt-3.5-turbo-1106  |

# Quick Query Commands🚀

Got a question that needs an answer, and that's it? This command group lets you fire off a single completion request to the OpenAI API without the hassle of long conversations. Just drop your query, get the info you need, and you're all set!

| Provider             |  Commands                  |
|----------------------|----------------------------|
| OpenAI               | `!gpt3`, `!gpt4`, `!gpt4l` |
| TextGenerationWebUI  | `!ai`                      |
| GroqCloud            | `!g`                       |

## Arguments:
1. **prompt** : A required argument specifying the text prompt for generating text.


## Usage Example:
```
CommandName [Options] <Argument1>
```

![Quick Query Commands Usage Exmaple](https://ucarecdn.com/655e590a-1664-4424-8123-ae3a4e546ee3/Screenshot_51.png)

## Options:
Options are not required and can be used in any combination, but I recomend using only one roleplay prompt at once.

- **`\<model>`**: AI will behave like selected character. You can find a comprehensive collection of prompts in the Prompt section of this Wiki.
- **`\l`**: The program automatically requires ChatGPT to restrict its responses to 250 characters by default. This option removes this restriction. I would advise against using this option due to the chat limitations in TF2.
- **`\stats`**: Collects important information related to a player's performance in game, collects data on kills, deaths, and the number of hours a player has spent playing the game on the Steam platform. Additionally, can also gather data about a player's country of origin, real name, and account age.
- **`\img`**: Sends screenshot of the primary monitor. Monitor and image detail can be changes using `img-detail` and `img-screen-id` options. OpenAI provider is the only one supported right now. This option is disable by default, to enable set `allow-img` option to `true` in appropriate command in `commands.yaml` file. Model must support image input (e.g. `gpt-4o`).

## Details

### !gpt3

#### Description:

High-speed, cost-effective OpenAI command intended for use with leveraging GPT-3 models.

---

### !gpt4

#### Description:
An OpenAI command powered by advanced GPT-4 models. Delivers cost-effective and well-rounded results surpassing the capabilities of the `!gpt3` command.

> [!TIP]
> When in doubt, opt for this command.

---

### !gpt4l

#### Description:

OpenAI command that leverages the powerful `gpt-4` model. While it may be slow and costly, it offers top-notch results.

---

### !ai

#### Description:
Generates text using the TextGenerationWebUI API, offering access to a variety of large language models

---

### !g

#### Description:
Generates text using the GroqCloud API, offering access to a variety of large language models

# Chat Commands 🗨️

This command bundle is your go-to for keeping the conversation flowing. You can ask multiple questions, share thoughts, and dive deep into topics while your chat history remains intact for seamless interactions. Feel free to explore, engage, and connect without limitations!

> [!IMPORTANT]
> To clear the chat, you can use the `!clear` command. For further information, please refer to the other sections of the document to learn more about its functionality.

| Provider             |  Commands       |
|----------------------|-----------------|
| OpenAI               | `!cgpt`, `!pc`  |
| TextGenerationWebUI  | `!chat`, `!pcc` |
| GroqCloud            | `!gc`, `!gpc`   |

## Arguments:
1. **prompt** : A required argument specifying the text prompt for generating text.


## Usage Example:
```
CommandName [Options] <Argument1>
```

## Options:
Options are not required and can be used in any combination, but I recomend using only one roleplay prompt at once.

- **`\<model>`**: AI will behave like selected character. You can find a comprehensive collection of prompts in the Prompt section of this Wiki.
- **`\clear`**: This command will attempt to clear the bot's behavior. Please note that this may not work as intended because the AI can pick up behavior from its previous responses.
- **`\l`**: The program automatically requires ChatGPT to restrict its responses to 250 characters by default. This option removes this restriction. I would advise against using this option due to the chat limitations in TF2.
- **`\stats`**: Collects important information related to a player's performance in game, collects data on kills, deaths, and the number of hours a player has spent playing the game on the Steam platform. Additionally, can also gather data about a player's country of origin, real name, and account age.
- **`\img`**: Sends a screenshot of the primary monitor. The monitor and image details can be changed using the `img-detail` and `img-screen-id` options. The OpenAI provider is the only one supported right now. This option is disabled by default. To enable it, set the `allow-img` option to `true` in the appropriate command in the `commands.yaml` file. The model must support image input (e.g., `gpt-4o`).

## Details

### !cgpt

#### Description:

OpenAI command intended to use to interact with global chat.

---

### !pc

#### Description:

OpenAI command intended to use to interact with private chat.

---

### !chat

#### Description:

TextGenerationWebUI command intended to use to interact with global chat.

---

### !pcc

#### Description:

TextGenerationWebUI command intended to use to interact with private chat.

---

### !gc

#### Description:

GroqCloud command intended to use to interact with global chat.

---

### !gpc

#### Description:

GroqCloud command intended to use to interact with private chat.

---

# All-Purpose and Other Commands🛠️
This command group is your go-to hub for managing the program, interacting with all Language Model Providers, and even kicking back with some fun stuff.

|  Commands       |
|-----------------|
| `!clear`        |
| `!rtd`          |
| `!gh`           |

## !clear

### Description:
Clears the chat history. Calling without arguments clears own private chat history for any user.


### Usage Example:
```
!clear [Options]
```

### Options:
Options are not required and can be used in any combination, but I recomend using only one roleplay prompt at once.

- **`\global` (admin only)**: Clears global chat history.
- **`\user='<username>'` (admin only)**: Clears private chat history for the specified user.

## !rtd

### Description:
Sends a random link to a YouTube meme or rickroll. The mode can be set in the `config.ini` file. This command takes no arguments or options. Simply type `!rtd` in the chat or catch those poor souls who forgot that they're on a Valve Casual server 😈

### Mode
- Mode 1: Sends a Rickroll.

- Mode 2: Sends a random link to a YouTube meme.
> [!NOTE]
> You can set your own list of video. Just edit `vids.txt` file.

## !gh

### Description:
Sends the [link](https://bit.ly/tf2-gpt3) to this repository. That's it!
