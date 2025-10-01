# Quickstart (Phase 1)

## Extract links from HTML (string input)
```
$html = Invoke-WebRequest -Uri https://example.com -UseBasicParsing | Select-Object -ExpandProperty Content
$doc = ConvertFrom-Html -String $html
$links = $doc | Find-Html -Selector 'a.download' -All | Get-HtmlAttribute -Name href
$links
```

## Fetch and parse directly (URI input; fail-fast default)
```
# Fails fast on network errors by default
$doc = ConvertFrom-Html -Uri 'https://example.com' -ErrorAction Continue  # override if you prefer non-terminating
$doc | Find-Html -Selector 'a.download' -All | Get-HtmlAttribute -Name href
```

## Parse local report and get text (encoding handling)
```
# Detect meta charset if present; otherwise UTF-8. Override with -Encoding if needed.
$doc = ConvertFrom-Html -Path './report.html' -Encoding 'utf8'
$metrics = $doc | Find-Html -Selector '#metrics' -First 1 | Get-HtmlText
$metrics
```

## Modify and re-emit HTML
```
$doc = ConvertFrom-Html -String '<div class="greet">Hello</div>'
# ... modify node(s)
$htmlOut = $doc | ConvertTo-Html
$htmlOut
```
