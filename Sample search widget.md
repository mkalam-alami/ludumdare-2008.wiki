This is the code for the sidebar widget providing the **search form**.

```
<style>
.search {
  text-align:center;
}

.search .searchbar-text {
  border: none;
  border-radius: 30px;
  padding: 4px 8px;
  line-height: 20px;
  width: 150px;
  opacity: 0.5;
}
.search .searchbar-text:focus {
  opacity: 1.0;
}

.search .searchbar-button {
  background: url('/compo/wp-content/themes/ludum/ld2014/search.png');
  background-repeat: no-repeat;
  background-position: 50% 50%;
  height: 28px;
  width: 32px;
  border: none;
  opacity: 0.5;
  vertical-align: top;
  cursor: pointer;
}
.search .searchbar-button:hover {
  opacity: 1.0;
}
</style>

<div class="search">
<form action="/compo/" method="get" class="searchbar"><input class="searchbar-text" name="s" id="searchbar-text" type="text" value="" maxlength="100"><input type="submit" class="searchbar-button" value="" title="Search"></form>
</div>
```
