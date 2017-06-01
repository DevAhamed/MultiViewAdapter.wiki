![MultiViewAdapter](https://raw.githubusercontent.com/DevAhamed/MultiViewAdapter/master/images/swipe-to-dismiss.gif)

An item can be deleted by a swipe gesture. To enable swipe gesture override the following method inside the viewholder,

```
    @Override public int getSwipeDirections() {
      return ItemTouchHelper.LEFT | ItemTouchHelper.RIGHT;
    }
```