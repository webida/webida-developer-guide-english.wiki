Webida client has two kinds of event systems, Pub/Sub System and EventEmitter.
Pub/Sub System is used to communicate between plugins. EventEmitter is for any modules inside of plugins.

### Pub/Sub System

| name space root | topic                                                                     | parameters | desc. |
|-----------|---------------------------------------------------------------------------------|---|---|
| workbench | workbench/context/changed<br>workbench/loading/started<br>workbench/loading/completed |   |   |
| editor    | editor/open<br>editor/save/all<br>editor/save/current<br>editor/save/data-source-id<br>editor/close/parteditor/close/all<br>editor/close/current<br>editor/close/others<br>editor/close/data-source-id<br>editor/dirty/current<br>editor/dirty/some<br>editor/clean/current<br>editor/clean/all   |   |   |
| toolbar   | toolbar/enable/newfile<br>toolbar/disable/newfile<br>toolbar/enable/findinfiles<br>toolbar/disable/findinfiles<br>toolbar/enable/gotofile<br>toolbar/disable/gotofile<br>toolbar/enable/runas<br>toolbar/disable/runas<br>toolbar/enable/deploy<br>toolbar/disable/deploy                                                                         |   |   |
| workspace |                                                                                 |   |   |
| project   |                                                                                 |   |   |
| build     |                                                                                 |   |   |
| view      |  view/open<br>view/close                                                        |   |   |
| part-container |                                                                            |   |   |
| part-system |                                                                               |   |   |
| layout    |                                                                                 |   |   |
| fs        |                                                                                 |   |   |
| remote    |                                                                                 |   |   |
| resources |                                                                                 |   |   |

### EventEmitter

to be continued..