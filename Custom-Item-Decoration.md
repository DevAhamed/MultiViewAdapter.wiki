![MultiViewAdapter](https://raw.githubusercontent.com/DevAhamed/MultiViewAdapter/master/images/multi-list.gif)

In the gif you might see that each view type has its own ItemDecoration. This is one of the main advantages of the MultiViewAdapter library. It provides a better way to draw the item decoration with out any if-else-if hell. The library also provides a simple DividerItemDecoration (similar to support library). Take a look at sample project for few item decoration implementation.

First step is to add the item decoration to the recyclerview. The RecyclerAdapter has ItemDecorationManager object which will be set as item decoration to the recyclerview.

```
  RecyclerAdapter adapter = new RecyclerAdapter();
  recyclerView.addItemDecoration(adapter.getItemDecorationManager());
```

Now create a class which implements ItemDecorator, which can be used with any ItemBinder.

```java

class SampleDecoration implements ItemDecorator {

  @Override public void getItemOffsets(Rect outRect, int position, @PositionType int positionType) {
    outRect.set(left, top, right, bottom);
  }

  @Override public void onDraw(Canvas canvas, RecyclerView parent, View child, int position,
      @PositionType int positionType) {
    // Add the onDraw code
  }
}

```

Now add the item decorator to the ItemBinder through constructor.


```java

class SampleItemBinder implements ItemBinder {

  public SampleItemBinder() {
    super(new SampleDecoration());
  }
}

```


#### Note :
The ``getItemOffsets`` and ``onDraw`` methods will be called for every viewholder. You don't need to add ``for`` loop here. Before writing your own ItemDecorator kindly take a look at SimpleDividerDecoration inside the library.

### Writing Custom Item Decoration

As mentioned earlier, you can write your own decoration class which implements ItemDecorator. The advantages of using ItemDecorator are : 
1. It will be called for correct ItemBinder - so you can add different decorations for each view type.
2. The methods are called for every view holder. So no need to create a for loop inside. Just set the insets and draw the decoration.
3. You get the PositionType integer which refers to the position of the viewholder inside the adapter. ie., Top row, left edge.

Here is a simple decoration : 

```java

public class SampleItemDecorator implements ItemDecorator {

  private final Rect mBounds = new Rect();
  private Paint myPaint = new Paint();

  public SampleItemDecorator() {
    myPaint.setColor(Color.rgb(240, 240, 240));
  }

  @Override public void getItemOffsets(Rect outRect, int position, int positionType) {
    outRect.set(0, 0, 0, 16);
  }

  @Override public void onDraw(Canvas canvas, RecyclerView parent, View child, int position,
      int positionType) {
    if (positionType == ItemDecorator.POSITION_LAST_ITEM) {
      return;
    }
    draw(canvas, parent, child);
  }

  @SuppressLint("NewApi") private void draw(Canvas canvas, RecyclerView parent, View child) {
    canvas.save();
    final int left;
    final int right;
    if (parent.getClipToPadding()) {
      left = parent.getPaddingLeft();
      right = parent.getWidth() - parent.getPaddingRight();
      canvas.clipRect(left, parent.getPaddingTop(), right,
          parent.getHeight() - parent.getPaddingBottom());
    } else {
      left = 0;
      right = parent.getWidth();
    }

    parent.getDecoratedBoundsWithMargins(child, mBounds);
    final int bottom = mBounds.bottom + Math.round(ViewCompat.getTranslationY(child));
    final int top = bottom - 16;

    canvas.drawRect(left, top, right, bottom, myPaint);
    canvas.restore();
  }
}

```

#### PositionTypeResolver

When implementing ItemDecorator interface, it provides an additional **positionType** parameter which wont be there in the regular ItemDecoration class. The **positionType** is an integer which along with ``PositionTypeResolver` class can be used to resolve the position of an item in the adapter.

For linear layout manager there are three possible position type values,
1. POSITION_FIRST_ITEM
2. POSITION_MIDDLE_ITEM
3. POSITION_LAST_ITEM

POSITION_FIRST_ITEM refers to the first item in the adapter. When ``setReverseLayout()`` is enabled, the last item in the data list refers to the first item in the adapter. These things are automatically taken care by the library. Also it is independent of the orientation of the layout manager. So you can directly understand the position of the item inside the layout manager.

For GridLayoutManager there are five possible positions. They are :
1. POSITION_LEFT
2. POSITION_TOP
3. POSITION_RIGHT
4. POSITION_BOTTOM
5. POSITION_MIDDLE

In GridLayoutManager the position type is the logical OR of the above positions. For example, if an item is on the top-right, then the positionType will be the logical OR of both POSITION_TOP and POSITION_RIGHT. This values needed to be decoded to understand the position of the item. So the library provides you an utility class which can be used to resolve the position for you.

PositionTypeResolver class has the following static methods,

1. ``isItemOnLeftEdge(@PositionType int positionType)`` - To identify whether the item is on left edge
1. ``isItemOnTopEdge(@PositionType int positionType)`` - To identify whether the item is on top edge
1. ``isItemOnRightEdge(@PositionType int positionType)`` - To identify whether the item is on right edge
1. ``isItemOnBottomEdge(@PositionType int positionType)`` - To identify whether the item is on bottom edge

This will be much useful when drawing decoration for GridLayoutManager.
