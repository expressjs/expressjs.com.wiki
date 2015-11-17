- [Formatting](#formatting)
- [Omit from translation](#omit-from-translation)
- [Existing translations](#existing-translations)

---
## Formatting

### Kramdown

The only kramdown element we use widely is for a block of JavaScript or shell script:

<pre>
~~~js
... //JS code
~~~
</pre>

And
<pre>
~~~sh
... //Shell commands
~~~
</pre>

This is equivalent to: 
```
<pre><code class="language-javascript">
...
</code></pre>
```

**NOTE**: With the current CSS, you have to put the HTML tags on the same line as the first line of code (and likewise for the closing tags).

It should be possible to simply global search & replace the Kramdown markup to avoid any issues.

**Alternative**: Instead of the above, we could enclose each code block with HTML comments, e.g.:

<pre>
&lt;!-- DO NOT TRANSLATE -->
~~~js
... //JS code
~~~
&lt;!-- END DO NOT TRANSLATE -->
</pre>


### Line endings

Need to change all EOL from LF to CRLF.  This will likely be a pre/post-processing task, unless
we find a way to get GH to accept CRLF endings--_looking into this - TBD_.

### Mark community vs. official translations

It probably makes sense for us to mark the pages that we have translate vs. those contributed by the community.

_Any issue with doing this?_

### Language directive

For intra-site links, use `{{ page.lang }}/` to insert the lang code.  However, these are currently NOT in the English content, and just adding them does not work.  We should be able to sort this out so it becomes a "no op" for translation.

_Details TBD_

### Page header

In the Jekyll header only the title text should be translated:

```
---
layout: page
title: Express database integration
menu: guide
lang: en
---
```

We can enclose this with YAML comments for the translators, like this:

```
### TRANSLATE ONLY "title" CONTENT IN THIS SECTION
---                                                                                          
layout: page
title: Express basic routing tutorial
menu: starter
lang: en
---
### END HEADER BLOCK - BEGIN GENERAL TRANSLATION
...
```
_Will that be sufficient?_

We would still need to ensure that the "title" text gets translated.

## Omit from translation

These pages probably shouldn't be translated.  While these are useful, they aren't really part of the technical documentation:
- http://expressjs.com/resources/applications.html - `/resources/applications.md`
- http://expressjs.com/resources/books-blogs.html - `/resources/books-blogs.md`

## Existing translations

| Lang  | Most recent commit | No. translated pages | Comments | Recom-<br/>mendation
| ---- | ---- | ---- | ---- | ----
| es | 3-15-2015 | 2 | | Translate
| ja | 9-1-2015 | 6 | Home page plus `/starter` content translated. | Retranslate or translate remainder
| ru | 11-09-2015 | 6 | Home page plus `/starter` content translated.  | Retranslate or translate remainder
| zh | 9-20-2015 | 6 | Home page plus most `/starter` content translated.  | Retranslate or translate remainder
| ko | 6-13-2015 |  2 | Home page plus installation translated. | Translate.
| pt-br | 11-13-2015 | All | Very recent | Keep.  Translate new content. 