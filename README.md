# Using Obsidian to generate Reports of collaborators

## How to use this repo

- Pull this repo to your local machine and open the folder with [Obsidian](https://obsidian.md/)

## Explanation
Demonstration how to use Obsidian to create dreaded NSF coauthor reports. 

> [!INFO] For context if you want to apply for [NSF](https://www.nsf.gov/) funding you usually have to list all people that you have collaborated with (i.e. applied for funding, worked on publications). 

I made this vault to demonstrate how to dynamically generate this information using [Obsidian Bases](https://help.obsidian.md/bases) and individual project notes (in this case publications and funding but the concept can easily be adopted to more types of notes).
### Steps
I will define multiple [Formulas](https://help.obsidian.md/formulas) in the [[People.base#Science Collaboration]] view to illustrate the steps in the process, you can also combine them into one giant formula (but that might be harder to debug in the future).

**Find all notes with a given person and myself in it** `works_with_me`
```
file.backlinks.filter(value.asFile().links.containsAny("Julius"))
```
- The check at the end needs to look for the correct file name, and in this state will also pick up [Aliases]() (see [[Old Paper with an alias author]] as example). 

**Find all notes relevant to a given reporting structure** in `relevant`
This will differ depending on your note organization and the requirements of your report. I have basically chosen to check the `type` property for a list of keywords (here "publication", "funding"), but you could implement this with tags for example. Or instead of including notes, you could set properties on non-relevant notes (i.e. [[Department lunch]]) to exclude them. 
```
formula.works_with_me.filter(value.asFile().properties.type.toString().lower().containsAny("publication", "funding"))
```

**Extract date candidates**
You might have different definitions of what 'last interaction' means in a given context. For instance if you apply for funding you might want to use the `awarded` date and for a finished paper `published` . Modify this as needed. 

```
formula.relevant.map([
    value.asFile().properties.awarded,
    value.asFile().properties.submitted,
    value.asFile().properties.published
  ]).flat()
  .filter(value.isType("date"))
  .sort()
  .reverse()
```

**Finally get the last interaction**
Now we just need to pick the newest of the dates with
```
formula.get_dates[0]
```

Thats it. Now you can create a filter that only displays people you interacted with in the last 2 years (I created this in another view for the exaplanation): 
![[People.base#Science Collaboration in the past 2 years]]

> [!IMPORTANT]
> You can see that [[Captain Picard]] is not shown here, since our collab was a while further back and I have never worked with [[Nina]]. The irrelevant [[Department lunch]] note was also not taken into account at all. 
> So now for the next NSF report you only have to make sure that you keep notes on your publications and coauthors recent with all the info the you need for the report. *You *

