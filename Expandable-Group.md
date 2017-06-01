![MultiViewAdapter](https://raw.githubusercontent.com/DevAhamed/MultiViewAdapter/master/images/expandable-group.gif)

To expand/collapse a group inside the adapter, you need to have a data manager which extends from DataGroupManager.

DataGroupManager accepts a header item and group of items. The model of can be different for header and group items.

Call ``toggleGroupExpansion()`` from header's viewholder. It will expand or collapse the group accordingly.

#### Note :

DataGroupManager's api is similar to DataListManager except the constructor. You can call same data list update operations on DataGroupManager as well but the animations will run only if the group is visible.