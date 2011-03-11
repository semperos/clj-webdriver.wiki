## Quick Start

Here's an example of logging into Github:

```clojure
    (use 'clj-webdriver.core)
    (def b (start :firefox "https://github.com"))

    ;; Click "Login" link
    (-> b
        (find-it {:text "Login"})
        click)
    
    ;; Input username/email into the "Login or Email" field
    (-> b
        (find-it {:class "text", :name "login"}) ; use multiple attributes
        (input-text "username"))
    
    ;; Input password into the "Password" field
    (-> b
        (find-it {:xpath "//input[@id='password']"}) ; even in "easy" mode, you still
        (input-text "password"))                     ; have :xpath and :css options
    
    ;; Click the "Log in" button"
    (-> b
        (<find-it :input {:value "Log"}) ; see special <find-it and <find-it> helpers
        click)                           ; also used optional tag arg, :input
```

## Usage

The best API documentation is the Marginalia documentation available [here][clj-webdriver-marg].

[clj-webdriver-marg]: http://semperos.github.com/clj-webdriver/uberdoc.html