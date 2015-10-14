The computations are written in JavaScript. And what you're doing when you're writing a computation is writing software. A lot of people are already writing software and have discovered some best practices around writing software. One of these is having a coding standard. This ensures your code looks the same independent of who is writing it or when.

JavaScript is a language that allows code to look ugly, this ugliness can make code hard to read.

Here are some guidelines for a coding standard:

1. Write field names and values in English. You don't know when someone that doesn't speak your language will have to read or debug your computation. The text shown to the client should of course always be in the language of the content, but the values and field names should be in English.
2. Write the complete computation, including comments, in English. There's no need for any non-English in the computation. The only exception to this could be the name of a certain diagnostical tool which only has a local version, for example a Germany-specific tool for measuring depression.
3. Use abbreviations only when your audience definitely knows what they mean. So PHQ9 may be a good example of this, we could assume all psychologists know what this abbreviation means. Definitely write out field names: `depr_prop_wk_avg` is harder to understand than `depression_property_week_average`.
4. Use proper indentation (perhaps use http://jsbeautifier.org/ for this)
5. Keep your lines under 80 characters wide, not everybody has a wide computer display.
6. When variable names have more than one word in them, separate them with underscores: `depression_average`, instead of `depressionaverage` or `depressionAverage`.
7. Keep all field names and variable names lowercase. If you keep them all lowercase you will prevent all problems that are caused by mixing up `Depression_Average` and `Depression_average`.
8. Indent your code with 4 spaces. The Minddistrict-platform editor also does this. It's a good idea to configure the editor on your computer to also do this.
9. Always use `===`, never use `==`.
10. Write if/else statements like so (mind the spaces and newlines)

Example:

    if (1 === 1) {
        foo = 3;
    }
