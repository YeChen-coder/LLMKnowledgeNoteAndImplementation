> English version of [CopilotStudioRelated.md](../CopilotStudioRelated.md). Original notes are written in Chinese/English mix.

# Copilot Studio Related

> Notes and rants from learning Microsoft Copilot Studio. Understood by comparing with Azure AI Foundry / AWS.

## Rant 1: People from different backgrounds read the "AI engineer" title completely differently

I've noticed that people from different backgrounds have completely different expectations and ideas of what an AI engineer is. Everyone might say "an AI engineer is this kind of engineer or that kind of engineer," but the differences are huge. Really huge.

I never felt this way before, because I'm a CS-trained person myself, and I studied computer science before the AI boom, getting a bachelor's degree in Computer Science and Technology. Back then it was still the era of going to Stack Overflow and copy-pasting code from the internet. ChatGPT was basically unusable at the time, let alone today's Codex and Claude Code. None of that existed at all.

So when I look at AI engineering questions, my thinking always starts from the code, from a very customized, very fundamental angle. The way I understand it: when you talk about AI engineering, building a knowledge base or RAG or whatever for a company, at the bottom you pretty much have to use some framework, like LangChain or something. I'm not talking about drag-and-drop GUIs. I mean you at least have to call someone's package. If you build a chatbot or an agent, you at least have to write some code into it.

Even though the automation that cloud platforms provide is actually pretty good now, my understanding was: on Azure you have to use Azure AI Foundry, on AWS you have to use Bedrock and AgentCore, and there has to be at least some code in there. Then you have to configure how it talks to Lambda, how it calls its functions, plus all the skills and MCP, then how the database flows, files have to go into Elastic File System, and then there's log retention, observability, and configuring all kinds of damn metrics. If I think all of that is the baseline, then in my understanding the AI engineer title is not a role you can buy cheap.

But while applying for jobs a while ago, I found some companies really were hiring engineers, the title really said that, and the job description, maybe not that detailed, was still a pure "do AI, do workflows, do RAG, do agents" description. But the salary they offered was extremely low. It made me feel that either they were coming from a very malicious mindset, deliberately grabbing people cheap in this terrible market, looking for "fallen phoenixes" (highly educated people forced by circumstances to take whatever they can get)... honestly, that's what I thought at the time. So I was a bit out of sync with the companies hiring for this role. I couldn't understand why they thought the role was only worth so little.

But later, when I happened to look at Copilot Studio content again, I realized maybe that's not what they meant. Maybe they weren't hiring from a bad mindset. Like I said, our different backgrounds really give us different perspectives. Even in a JD this small and this explicit, with very standard wording, all the "be familiar with", "be professional with", we still read it differently.

When I see a job description like that, my reading is always that this thing needs some code, or at least you need to understand its logic and how the flow goes. Otherwise how do you configure all of it? How do you set up the database, set up this, set up that? Take RAG: how it processes text, how it handles different formats, especially when the sources are very complex. You at least have to clean it up before it goes in, otherwise when you chunk it and later do semantic matching, it will definitely break, it will definitely fail to match.

But I found that Copilot Studio really handles all of it. Copilot Studio should sit in the same niche as Amazon Q Business on the AWS side: completely mindless, pure clicking. All the messy sources and preprocessing need no human work at all. You just click: this website can be a source, that one can be a source.

Also, when I saw all the "workflow" and "agentic" stuff in the JDs, my thought was: doesn't this need something like PydanticAI, or building my own harness? But maybe they just meant clicking around inside copilotstudio.microsoft.com, in Power Automate and the visual workflow designer. I was overthinking it.

I'm telling you, now I really get it. Why, in an interview, when I said my text sources update automatically, the interviewer had a "why are you talking about something this boring" face. Maybe in their eyes this doesn't need configuring at all, it isn't something that needs extra setup, because once you add the URL as a source, the platform does it for you automatically. But on my side I really built a scheduled cron job, one that really fetches the latest documents on a schedule, puts them into S3, then does the embedding. That's the workflow I built.

Anyway, in the eyes of some of the people hiring for this role, they just want someone who clicks. Honestly, does clicking really need a human? Why not let Claude Code do the clicking? All the computer use stuff is already pretty good. But it really is only worth 60k, really only worth 60k CAD a year. Now I get what they meant: maybe from the start they never planned any deep customization. Internal or external, they never planned to hire someone who writes code.

But back then I didn't know that. Back then I thought they wanted a fairly professional person, so I used that standard to estimate the complexity and workload of the job, and felt that 60k for this workload, this difficulty, and the amount of continuous learning it needs just didn't match. In short, everyone understands it differently, and everyone's expectations are different.

## Note 1: Copilot Studio is pure clicking; the only blocker was permissions

Copilot Studio is pure clicking. Really pure clicking. There's basically nothing about embeddings, matching, semantics, any of that. It has nothing to do with any of that. While doing it, 10 minutes is basically enough, not even 10 minutes: literally 3 minutes per agent, 3 minutes per agent.

The biggest problem I hit was permissions. I had an Azure account, but I had never set up a Copilot Studio user license before, so I spent quite a long time fiddling with just that. Then there were all kinds of permission questions: which scope can this permission be, a single environment or the whole tenant, this and that. That was basically the only blocker.

## Note 2: Copilot Studio can use agents from Foundry directly

Copilot Studio can use agents from Foundry directly. And agents in Foundry aren't hard either, it's also just clicking.

Adding a knowledge source is just these clicks:

`Knowledge → + Add knowledge → Public websites`

Another rant: doing this by hand is really a lot of work. Now I really get why another interviewer had zero interest in this. He had zero interest in data processing and cleaning up for sources in different formats. True: if the cloud platform handles all of it, it's no longer something that needs a worker to do by hand.

### Note: the Public websites source relies on the Bing index

Watch out: if you use a website as its source, it actually relies on Microsoft Bing's index. If Bing hasn't indexed that website, it can't find the content and can only say it doesn't know. It searches online. At its core, it's still just an online search.

## Note 3: Publish and Channels

To publish, there's a **Publish** button at the top right, then you pick a **Channel**. You can pick **Teams and Microsoft 365 Copilot**, or you can make it something embedded in another web page of your own.

In Teams, it's a bit like a Telegram bot: you treat it as a contact. In Microsoft 365 Copilot, it sits in the Copilot side panel and you can use it directly.

Anyway:

> The strength of Copilot Studio is distribution: the agents show up right in Teams and Copilot, which employees already use every day. So there is no separate front end needed, and it also inherits AAD (Azure Active Directory, now Microsoft Entra ID) sign-in.
