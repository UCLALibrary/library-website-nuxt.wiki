## Redirect formatting for [`public/_redirects`](https://github.com/UCLALibrary/library-website-nuxt/blob/main/public/_redirects)
Netlify is very forgiving here — but there is a recommended way to avoid subtle bugs.

:white_check_mark: Recommended format  
Use one or more spaces or a tab between fields:
`/source-path    /destination-path    301`  
or  
`/source-path /destination-path 301`

:point_right: Most teams prefer tabs or aligned spaces for readability.

:warning: What actually matters (rules)

Netlify parses `_redirects` like this:

`<from> <to> [status] [conditions]`

So:

+ Fields are separated by whitespace (space OR tab)
+ Multiple spaces = OK
+ Tabs = OK
+ Mixed = OK

:x: What breaks things

1. Missing space
`/source-path/destination   ❌ (invalid)`
2. Inline comments
`/source /dest 301 # comment   ❌ (breaks)`
3. Spaces inside URLs
`/bad path /dest   ❌`

:+1: Best practice (what I recommend for your file)

Since your file is large:  

Use tabs for consistency
```
/about/foo	/about/bar	301
/about/baz	https://example.com/	301!
```

Benefits:

+ Cleaner diffs in Git
+ Easier to scan
+ No ambiguity


Optional (nice formatting)  
You can align columns like this:
```
/about/foo                                   /about/bar                                   301
/about/very-long-path-name                   https://external.com/something-long           301!
```
…but this is just cosmetic.

### TL;DR  

Use space or tab → both are valid

+ Use tabs or consistent spacing → recommended
+ Never inline comments
+ At least one whitespace required between fields