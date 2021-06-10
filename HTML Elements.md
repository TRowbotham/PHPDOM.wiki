A list of HTML elements that implement additional methods or properties. If the the element isn't listed, then support
for properties and methods on that element have not been implemented.

Most global attributes and legacy attributes are not supported. So you won't be able to do
`$element->onload`, but instead will need to do `$element->getAttribute('onload')`;

## Table of Contents

<!-- TOC -->

- [HTMLAnchorElement](#htmlanchorelement)
- [HTMLAreaElement](#htmlareaelement)
- [HTMLBaseElement](#htmlbaseelement)
- [HTMLElement](#htmlelement)
- [HTMLImageElement](#htmlimageelement)
- [HTMLLinkElement](#htmllinkelement)
- [HTMLMetaElement](#htmlmetaelement)
- [HTMLStyleElement](#htmlstyleelement)
- [HTMLTableCellElement](#htmltablecellelement)
- [HTMLTableColElement](#htmltablecolelement)
- [HTMLTableElement](#htmltableelement)
- [HTMLTableRowElement](#htmltablerowelement)
- [HTMLTableSectionElement](#htmltablesectionelement)
- [HTMLTemplateElement](#htmltemplateelement)
- [HTMLTimeElement](#htmltimeelement)
- [HTMLTitleElement](#htmltitleelement)
- [HTMLHyperlinkElementUtils](#htmlhyperlinkelementutils)

<!-- /TOC -->

✔ = Implemented ❌ = Not Implemented

## HTMLAnchorElement

includes [HTMLHyperlinkElementUtils](#HTMLHyperlinkElementUtils)

| Feature        | Status | Notes |
| -------------- | ------ | ----- |
| target         | ✔     |       |
| download       | ✔     |       |
| ping           | ✔     |       |
| rel            | ✔     |       |
| relList        | ✔     |       |
| hrefLang       | ✔     |       |
| type           | ✔     |       |
| text           | ✔     |       |
| referrerPolicy | ❌     |       |

## HTMLAreaElement

includes [HTMLHyperlinkElementUtils](#HTMLHyperlinkElementUtils)

## HTMLBaseElement

| Feature | Status | Notes |
| ------- | ------ | ----- |
| href    | ✔     |       |
| target  | ✔     |       |

## HTMLElement

| Feature           | Status | Notes                   |
| ----------------- | ------ | ----------------------- |
| accessKey         | ❌     |                         |
| accessKeyLabel    | ❌     |                         |
| autocapitalize    | ❌     |                         |
| autofocus         | ❌     |                         |
| contentEditable   | ✔     |                         |
| dataset           | ✔     |                         |
| dir               | ✔     |                         |
| draggable         | ✔     |                         |
| enterKeyHint      | ❌     |                         |
| hidden            | ✔     |                         |
| inputMode         | ❌     |                         |
| isContentEditable | ✔     |                         |
| spellcheck        | ✔     | Implemented, but broken |
| tabIndex          | ✔     | Implemented, but broken |
| lang              | ✔     |                         |
| innerText         | ❌     |                         |
| outerText         | ❌     |                         |
| nonce             | ❌     |                         |
| translate         | ✔     |                         |
| click()           | ❌     |                         |
| focus()           | ❌     |                         |
| blur()            | ❌     |                         |

## HTMLImageElement

| Feature | Status | Notes |
| ------- | ------ | ----- |
| src     | ✔     |       |

## HTMLLinkElement

| Feature        | Status | Notes |
| -------------- | ------ | ----- |
| href           | ✔     |       |
| crossOrigin    | ✔     |       |
| rel            | ✔     |       |
| as             | ❌     |       |
| relList        | ✔     |       |
| media          | ✔     |       |
| integrity      | ❌     |       |
| hrefLang       | ✔     |       |
| type           | ✔     |       |
| sizes          | ✔     |       |
| imageSrcset    | ❌     |       |
| imageSizes     | ❌     |       |
| referrerPolicy | ❌     |       |
| disabled       | ❌     |       |

## HTMLMetaElement

| Feature   | Status | Notes |
| --------- | ------ | ----- |
| name      | ✔     |       |
| httpEquiv | ✔     |       |
| content   | ✔     |       |

## HTMLStyleElement

| Feature | Status | Notes |
| ------- | ------ | ----- |
| media   | ✔     |       |
| type    | ✔     |       |

## HTMLTableCellElement

| Feature   | Status | Notes |
| --------- | ------ | ----- |
| colSpan   | ✔     |       |
| rowSpan   | ✔     |       |
| headers   | ✔     |       |
| cellIndex | ✔     |       |
| scope     | ❌     |       |
| abbr      | ❌     |       |

## HTMLTableColElement

| Feature | Status | Notes |
| ------- | ------ | ----- |
| span    | ✔     |       |

## HTMLTableElement

| Feature         | Status | Notes |
| --------------- | ------ | ----- |
| caption         | ✔     |       |
| createCaption() | ✔     |       |
| deleteCaption() | ✔     |       |
| tHead           | ✔     |       |
| createTHead()   | ✔     |       |
| deleteTHead()   | ✔     |       |
| tFoot           | ✔     |       |
| createTFoot()   | ✔     |       |
| deleteTFoot()   | ✔     |       |
| tBodies         | ✔     |       |
| createTBody()   | ✔     |       |
| rows            | ✔     |       |
| insertRow()     | ✔     |       |
| deleteRow()     | ✔     |       |

## HTMLTableRowElement

| Feature         | Status | Notes |
| --------------- | ------ | ----- |
| rowIndex        | ✔     |       |
| sectionRowIndex | ✔     |       |
| cells           | ✔     |       |
| insertCell()    | ✔     |       |
| deleteCell()    | ✔     |       |

## HTMLTableSectionElement

| Feature     | Status | Notes |
| ----------- | ------ | ----- |
| rows        | ✔     |       |
| insertRow() | ✔     |       |
| deleteRow() | ✔     |       |

## HTMLTemplateElement

| Feature | Status | Notes |
| ------- | ------ | ----- |
| content | ✔     |       |

## HTMLTimeElement

| Feature  | Status | Notes |
| -------- | ------ | ----- |
| dateTime | ✔     |       |

## HTMLTitleElement

| Feature | Status | Notes |
| ------- | ------ | ----- |
| text    | ✔     |       |

## HTMLHyperlinkElementUtils

| Feature  | Status | Notes                                                                 |
| -------- | ------ | --------------------------------------------------------------------- |
| href     | ✔     |                                                                       |
| origin   | ✔     | Do not rely on for security as document URLs are user provided values |
| protocol | ✔     |                                                                       |
| username | ✔     |                                                                       |
| password | ✔     |                                                                       |
| host     | ✔     |                                                                       |
| hostname | ✔     |                                                                       |
| port     | ✔     |                                                                       |
| pathname | ✔     |                                                                       |
| search   | ✔     |                                                                       |
| hash     | ✔     |                                                                       |
