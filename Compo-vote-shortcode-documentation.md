The `[compo-vote]` shortcode is used for the old theme voting system. It's now replaced by the newer and shinier theme [voting site](https://github.com/ludumdare/ludumdare/tree/master/public-theme), but here's how it works.

## Shortcode reference

```
Voting mode:  [compo-vote:open:Chocolate;Pasta;Pizza;Marmite]
Show results: [compo-vote:closed:Chocolate;Pasta;Pizza;Marmite]
```

* Attribute 1 : State of vote. Possible states: "open", "closed"
* Attribute 2 : List of available options, separated by a ";".

## Usage

Very simple:

* Just create a Wordpress page, write a message, and an insert the shortcode at the end of the post with the wanted list of available options, and the state set as "open".
* When voting is over, switch the state to "closed". The results will be computed and cached the first time the results page is displayed.

> Fun fact: you don't need to be an admin to use this, so everyone can create polls on his posts.