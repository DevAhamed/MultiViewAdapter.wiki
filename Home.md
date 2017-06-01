![MultiViewAdapter](https://raw.githubusercontent.com/DevAhamed/MultiViewAdapter/master/images/MultiViewAdapter-Article-1.jpg)

## MultiViewAdapter - What?

MultiViewAdapter is an utility library which is written in java targeting towards android developer who write adapters for RecyclerView with multiple view support.

## Why this library?

RecyclerView is an important widget in the Android framework and a large percentage of the Android apps out there use it. It’s a powerful tool that covers many generic use-cases. However, because of this flexibility, there’s a bit of work involved to create an adapter.

The support for multiple viewtypes was one of the advantages of RecyclerView over legacy listview. But displaying multiple viewtypes requires a lot of boilerplate code. It can quickly get out of hand if you have more than three viewtypes. You may have multiple if-else conditions, switch cases, and so on. Unfortunately, there is no easy way to reuse the creation and binding code of viewholders.

MultiViewAdapter is meant to solve this exact problem. There are a number of solutions available already, but such libraries have a few restrictions:
1. Your data objects should have a common parent, which can interfere with your object modeling.
2. You are forced to keep layout resource ID inside the model class itself. Again, this breaks dependency hierarchy.
3. You are allowed to manage the view type ID yourself. Usually layout resource ID is returned as a view type. So you can’t use the same layout file for two different view types.
4. They don’t take advantage of DiffUtil.
5. You have to write switch cases, if you want to have different item-decorations/span-size/selection-modes for different view types.

MultiViewAdapter solves all of these requirements. The library was specifically designed in a way that won’t interfere with your object modeling and hierarchy.