Webida client has two kinds of event systems, Pub/Sub System and EventEmitter.
Pub/Sub System is used to communicate between plugins. EventEmitter is for any modules inside of plugins.

### Pub/Sub System

| namespace | topic                                                                     | parameters | desc. |
|-----------|---------------------------------------------------------------------------------|---|---|
| workbench | workbench/context/changed<br>workbench/loading/started<br>workbench/loading/completed |   |   |
| editor    | editor/open<br>editor/save/all<br>editor/save/current<br>editor/save/data-source-id<br>editor/close/parteditor/close/all<br>editor/close/current<br>editor/close/others<br>editor/close/data-source-id<br>editor/dirty/current<br>editor/dirty/some<br>editor/clean/current<br>editor/clean/all   |   |   |
| toolbar   | toolbar/enable/newfile<br>toolbar/disable/newfile<br>toolbar/enable/findinfiles<br>toolbar/disable/findinfiles<br>toolbar/enable/gotofile<br>toolbar/disable/gotofile<br>toolbar/enable/runas<br>toolbar/disable/runas<br>toolbar/enable/deploy<br>toolbar/disable/deploy                                                                         |   |   |
| workspace | workspace/node/deleted<br>workspace/node/selected<br>workspace/node/selected/none<br>workspace/node/shown<br>workspace/node/status/changed<br>workspace/nodes/deleting                                                  |   |   |
| project   | project/config/load-completed<br>project/config/changed<br>project/wizard/created<br>project/run/config/changed<br>project/run/config/show<br>project/run/config/hide                                                                       |   |   |
| build     | project/build/start<br>project/build/end<br>project/build/progress<br>project/build/cleaned<br>project/build/done                                                                         |   |   |
| view      |  view/open<br>view/close                                                        |   |   |
| part-container |                                                                            |   |   |
| part-system |                                                                               |   |   |
| layout    |                                                                                 |   |   |
| fs        |                                                                                 |   |   |
| remote    |                                                                                 |   |   |
| resources |                                                                                 |   |   |

### EventEmitter

to be continued..