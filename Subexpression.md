A subexpression starts with ``$(`` and ends with ``)``

###### Example

```powershell
"Hello $(Get-Name -Input $input)!"
```

### Scopes

``$(`` and ``)`` are scoped as **punctuation.section.parens.begin** and **punctuation.section.parens.end** respectively. The whole subexpression are give the scope of **meta.subexpression** and all the syntax rules are included within the braces.