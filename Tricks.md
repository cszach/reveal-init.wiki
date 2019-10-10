This wiki page contains cool tricks that you can use. If you've discovered a new
trick, don't hesitate to tell me about it in a GitHub issue or contact me
personally via [e-mail](mailto:you_create@protonmail.com).

Table of Content
----------------

1. [Using `alias`](#using-alias)
2. [`<h1>`'s inner HTML](#h1s-inner-html)

Using `alias`
-------------

If you frequently invoke the same arguments over and over with `reveal-init`,
you can make use of `alias`.

```shell
alias rinit="reveal-init --git --title 'My presentation' --plugins zoom-js - --short-tab"
```

You can then use your defined `alias` like this:

```shell
rinit new_slides
```

Because `reveal-init` is very flexible, you can address the behaviors of the
options invoked in the `alias`. For example, if you need to use different
plugins:

```shell
rinit --plugins notes notes-server - new_slides
```

...or use long tabs instead of short tabs because the majority of the people you'll
work with prefer long tabs:

```shell
rinit --long-tab new_slides
```

...or use a different title:

```shell
rinit --title "Tweaking Reveal.js" new_slides
```

The reason why those are possible is due to the way `reveal-init` reads command
line arguments. `reveal-init` allows you to specify an option more than once.
The later instances of an option _**override**_ the former ones. For example:

```shell
reveal-init -t "My presentation" -t "Tweaking Reveal.js" my_slides
```

Running the above command will result in a presentation with the title "Tweaking Reveal.js" (not "My presentation"). The input for the `-t` option on the right
will override the one on the left. This is also true with other options, such as
`--theme`, `--plugins`, or `--lib`.

`<h1>`'s inner HTML
-------------------

`reveal-init`'s `--header` option adds a `<h1>` HTML element in your slide
deck's first slide. It basically writes the value given to it between the `<h1>`
opening and closing tags, or in other words, the value given to `--header` is
`<h1>`'s inner HTML. So you can, say, add a break line element to break your
header text into multiple lines:

```shell
reveal-init --header "A Look at Machine Learning" -f white machine_learning
```

```shell
reveal-init --header "A Look at<br />Machine Learning" -f white machine_learning
```

|![](img/tricks/01.png)|![](img/tricks/02.png)|
|:---:|:---:|

Many more are possible, such as changing text size:

```shell
reveal-init --header "The Psychology of Market Customers" -f league market_customers
```

```shell
reveal-init --header "The Psychology<br /><span style=\"font-size: 0.7em\">of</span><br />Market Customers" -f league market_customers
```

|![](img/tricks/03.png)|![](img/tricks/04.png)|
|:---:|:---:|

Remember to escape characters when necessary.

<!-- Using --ls-themes and --ls-plugins on a slide project dir (to see its theme and plugins) -->
