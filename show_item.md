- Instead of a function, you can choose to provide a list of test elements (or equivalently a timeline) to `show_item`.
- These test elements will presumably be reactive pages
- These reactive pages can access the "item" data.frame row by getting the local variable termed `item` from the state object. e.g. 

```r
list(
  psychTestR::reactive_page(function(state, ...) {
    item <- psychTestR::get_local("item", state)
    page_1(item)
  }),
  psychTestR::reactive_page(function(state, ...) {
    item <- psychTestR::get_local("item", state)
    page_2(item)
  }))
```

- The format of these reactive pages is arbitrary, with one constraint: after finishing, the `answer` variable must be set so that psychTestRCAT can compare it to the `answer` column in the item_bank. The `answer` variable is set automatically in template pages such as `NAFC_page()`. You can set it manually by running `answer(state) <- val`.