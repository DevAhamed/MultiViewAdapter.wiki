![MultiViewAdapter](https://raw.githubusercontent.com/DevAhamed/MultiViewAdapter/master/images/MultiViewAdapter-Article-5.jpg)

MultiViewAdapter provides easy way to add choice mode for the recyclerview. There are three types of mode available

1. SELECTION_MODE_SINGLE - Single selection. You cannot deselect the item without selecting other item. Similar to a RadioGroup
2. SELECTION_MODE_SINGLE_OR_NONE - Single selection. You can deselect the item previously selected item
3. SELECTION_MODE_MULTIPLE - Multiple selection

To make the adapter with choice mode, use ``SelectableAdapter`` instead of RecyclerAdapter and set selection mode.
 
```
    SelectableAdapter adapter = new SelectableAdapter();
    adapter.setSelectionMode(SelectableAdapter.SELECTION_MODE_SINGLE);
```

To select an item, inside the viewholder call ``toggleItemSelection()`` method. For example,

```java
  static class ViewHolder extends BaseViewHolder<SelectableItem> {

    ViewHolder(View itemView) {
      super(itemView);
      setItemClickListener(new OnItemClickListener<SelectableItem>() {
        @Override public void onItemClick(View view, SelectableItem item) {
          toggleItemSelection();
        }
      });
    }
  }
```

#### Set selected items

You can set selected items for a DataListManager. Just call setter method.

```
  dataListManager.setSelectedItem(M item); // Single
  dataListManager.setSelectedItems(List<M> item); // Multiple
```

#### Get selected items

You can get selected items for a DataListManager. Just call getter method.

```
  dataListManager.getSelectedItem(); // Single
  dataListManager.getSelectedItems(); // Multiple
```

#### Set listener for selection changes

You can set a listener to get a callback when item/s are selected or unselected.

For single item : 

```
  dataListManager.setItemSelectionChangedListener(
     new ItemSelectionChangedListener<M>() {
        @Override
        public void onItemSelectionChangedListener(M item, boolean isSelected) {
           
        }
     });
```

For multiple items : 

```
  dataListManager.setMultiSelectionChangedListener(
      new MultiSelectionChangedListener<M>() {
          @Override
          public void onMultiSelectionChangedListener(List<M> selectedItems) {
        
          }
      });

```


#### Notes : 
You can use an ItemBinder with either RecyclerAdapter or SelectableAdapter. No need to change any implementations.