## Translatable elements

For a .md document, enumerate what is translatable content and what is not.

TBD

### Kramdown

The only kramdown element we use widely is for a block of JavaScript or shell script:

```
~~~js
... //JS code
~~~
```

And
```
~~~sh
... //Shell commands
~~~
```

This is equivalent to: 
```
<pre><code class="language-javascript">
...
</code></pre>
```

**NOTE**: With the current CSS, you have to put the HTML tags on the same line as the first line of code (and likewise for the closing tags).

## Omit from translation?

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