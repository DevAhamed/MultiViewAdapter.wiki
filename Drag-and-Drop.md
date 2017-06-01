![MultiViewAdapter](https://raw.githubusercontent.com/DevAhamed/MultiViewAdapter/master/images/drag-and-drop.gif)

An item can be moved any place of another item - only constraint is view type should be same foe both items. It can be moved between DataListManagers.

To enable drag and drop gesture override the following method inside the viewholder,

```
    @Override public int getDragDirections() {
      return ItemTouchHelper.LEFT
          | ItemTouchHelper.UP
          | ItemTouchHelper.RIGHT
          | ItemTouchHelper.DOWN;
    }
```