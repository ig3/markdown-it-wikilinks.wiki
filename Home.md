Welcome to the [@ig3/markdown-it-wikilinks](https://github.com/ig3/markdown-it-wikilinks) wiki!

This came about because I was using [markdown-it](https://github.com/markdown-it/markdown-it) to build a Wiki site and wanted to support Wiki style links `[[Page Title]]`. Searching through [markdown-it plugins](https://www.npmjs.com/search?q=keywords:markdown-it-plugin) I found [markdown-it-wikilinks](https://www.npmjs.com/package/markdown-it-wikilinks) and thought I was done.

But using markdown-it-wikilinks, I found a bug: if the page title had more than one space in it, the link was wrong (e.g. `[[Multi Space Example]]`) - only the first space was replaced by '_'. The fix was trivial: add the global flag to the regex that replaced the spaces. Checking [the repository](https://github.com/jsepia/markdown-it-wikilinks), I found it hadn't been updated in four years but the fault had only been reported a few days ago: [issue #3](https://github.com/jsepia/markdown-it-wikilinks/issues/3). Obviously, the package wasn't used very much. There were only 7 forks and reviewing them I found some had fixed the fault and others had other interesting enhancements. So, I decided to create this fork, to combine changes from a few of the existing forks.

What is changed from [markdown-it-wikilinks](https://github.com/jsepia/markdown-it-wikilinks):

 * change all spaces to '_' in postProcessPageName
 * add option linkPattern to set the regular expression used to find wikilinks
 * add '-' to the default linkPattern so page titles can include '-' characters

Three little changes and now my Wiki supports wikilinks.




