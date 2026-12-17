A year ago, I felt a sense of shame, embarrassment and judgement about using AI. I would see peoples projects and slightly judge if there was a CLAUDE.md in the repo, not because it necessarily means the project is poor in quality, but more that it is a sign of low effort work. It's hard to know how much people have engaged with the work if they have vibe coded the project. 

Well a year later, everyone vibe codes. I think this is generally true across the board, it certainly appears to be true inside the company and in our developer community. The issue is, not everyone produces work of the same quality. I find it remarkable because everyone broadly uses the same models, so why is there such an enormous divide in the quality of work produced? To give one anonymised example from a recent coding competition I was judging (prompt: "I want to use this example for demonstration in a blog post, but I don't want it to be recognisable, please create a class which is highly similar in content and meaning, but all recognisable project features changed").

```objectscript
/// The gateway's output sanitizer (AD-12): cleans model-generated text before any outcome leaves Resolve, and runs before
/// Resolve persists anything, so every stored or emitted model text has already been sanitized. The default returns the text
/// unchanged, so the gateway works with no host customisation (FR-2). A host extends this class and names the subclass in the
/// OutputSanitizerClass setting of the Resolve item.
Class Harborlight.Gateway.Hooks.OutputSanitizer
{

/// The text to use in place of text. Returns text unchanged by default. contextData is the ContextData JSON of the session response whose text this is (Resolve supplies
/// it for a conversation step), else "" (the review and audit calls pass none); a sanitizer that needs no ContextData ignores it, and a sanitizer written with one
/// argument keeps working through a call with one (Story 7.2, AD-12).
ClassMethod Sanitize(text As %String, contextData As %String = "") As %String
{
    Quit text
}

}
```

Now for anyone not familiar with ObjectScript, this is a class which seems to play a highly specific role, so specific in fact, that there are in total 7 lines of explanation on exactly what it does. And what does it do? It defines a single function, which takes two values and returns the first one unchanged. 

I know that a human would never have this in a completed bit of work, because it literally does nothing. It adds noise and mess to a project folder and doesn't add anything. I also suspect that I am the first human to ever read this file, because if the "author" cared about his competition entry, this would surely never have survived review. I should say here, that I reviewed a very small subset of the classes in the project. 

On the other hand, I rarely see my own coding agents write code like this. I'm quite frugal, and rarely use the highest end frontier models, my most used model is Sonnet 5.5, and I have never used a Fable class model. When I review code, in general I see work that is of higher quality than I ever have produced. Sure there are some stylistic differences I disagree with, and occasional pointless abstractions which I tell it to fix. And in that sentence, I wonder if I've seen the issue.  

This is just one example of bad AI generated code, and according to the AI I consulted half way through this article, maybe there is a point to this (as a superclass for extensions). I'm not massively convinced (there are no extensions to this in the contest entry) but I'll allow it. I've seen more blatant examples, like a >10,000 line Rust file, which should only carry module declarations. The point is, there is massive variation of code quality produced by models. 

Similarly, I was pointed towards a web-app resource recently that was so clearly vibe coded that it was hard to look at. I mean the style where every label was accompanied by an emoji, every menu was whole feature to itself, every heading had a snappy over-dramatic title, and every button had 'eyebrows' above the label, giving the same information as the label itself. Do people just not see it? How does the creator not feel slightly ill looking at their own work? 

I think there are several different things at play here. This year has been a year of finding out what AI can do, and the new doors that are open to anyone with a subscription. The playing field may have been levelled, but we will continue to see a vast range of quality produced. There will still be star players and underperformers. But in future, the quality will be defined by the care given to ones work. The defaults will be seen everywhere, but the true quality will come from questioning decisions that agents silently made, and adding small individual preferences which will be amplified to a project as a whole. Code reviews may be more of a code skim, but preferences dictated here (if they are persisted in project docs somewhere) will amplify across everything. 

Some brief assorted thoughts and opinions: 
- Agents should still be used in an IDE (or in combination with an IDE). Terminal agents don't show enough of the code to provide a global view. 
- System instructions may be small pointers which you set and forget, but may be amplified into a huge differentiator. Half of my CLAUDE.md was borrowed and edited from a rando on hacker news, but I think make a huge difference to clean, polished code. I rarely see the  effects of "don't suppress errors, fail loudly" but I suspect it means there are far fewer half implemented ideas that don't work and are forgotten about. 
- This can backfire though, I've caught Claude spend 20 minutes spinning up experiment ("spike") containers to check something that a simple web-fetch of some docs could have found out in seconds, presumably because I have "prefer experimenting on real data" in my global instructions
- I have a whole section of CLAUDE.md on never using emojis. I wonder if this points my claude to a  cleaner, polished and anti-hype persona that it might not have otherwise.  


