# ComprehensiveRvAdapter

This recycler view adapter handles:
- item click
- single selection
- multiple view types
- nested items
- loading more content (by scrolling to the end of the view).

It supports:
- header view
- empty view
- loading view
- loading more view.

The adapter also offers generic operations on its data (add, remove, update items).
For other actions supported refer to the code. 

## Features
### Item Click
`OnItemClickListener` can be set to handle clicks on item views:
```
adapter.setOnItemClickListener(object : OnItemClickListener {
     override fun onItemClick(position: Int) {
         //handle item click
     }
})
```

## Single Selection
To make the views selectable in the adapter:
```
adapter.setSelectable(true) //use method select(position) to select a view
```

## BaseRecyclerViewItem

The adapter can handle multiple view types and nested items.
In order to be able to define them, items used in the adapter must implement :

```
interface BaseRecyclerViewItem {
    fun getRecyclerViewItemType(): Int = 0

    fun getNestedViewItems(): List<BaseRecyclerViewItem>? = null
}
```

To handle multiple views, layout resource IDs or custom views must be set. For this reason the adapter includes two abstract methods to be implemented:
```
override fun getLayoutRes(viewType: Int): Int {
    return when (viewType) {
        HEADER_VIEW_TYPE -> R.layout.example_layout_header_view
        EMPTY_VIEW_TYPE -> R.layout.example_layout_empty_view
        else -> 0
    }
}

override fun getItemView(parent: ViewGroup, viewType: Int): View {
    val context = parent.context
    return when (viewType) {
        MY_VIEW_TYPE -> {
            //create your custom view
        }
        else -> throw IllegalArgumentException("View type $viewType not supported!")
    }
}
```
Important: `onCreateViewHolder` in the adapter will first check if `getLayoutRes` returns a value greater than 0 and in that case will create a `View` to be included in the view holder using that resource ID.

If `getLayoutRes` returns 0, the adapter will use the `View` returned by `getItemView`.

## Loading More
The adapter supports loading more content by scrolling to the end of the recycler view.
It adds automatically a loading view at the bottom that can also handle failures by clicking on the view to retry.

`OnLoadMoreListener` can be set to use this feature:
```
adapter.setOnLoadMoreListener(object : OnLoadMoreListener {
    override fun onLoadMore() {
        //fetch more data
    }
})
```
After setting the listener, `LoadingRecyclerViewItem` is added to the end of the list of items. 

`LoadingRecyclerViewItem` extends `BaseRecyclerViewItem` and `getRecyclerViewItemType` returns `LOADING_MORE_VIEW_TYPE` (value 400).

## Header View
The adapter allows to add a header view:
```
adapter.addHeader()
```
This instruction adds `HeaderRecyclerViewItem` to the beginning of the list of items.

`HeaderRecyclerViewItem` extends `BaseRecyclerViewItem` and `getRecyclerViewItemType` returns `HEADER_VIEW_TYPE` (value 100).

## Empty View
The adapter supports empty/sad views.
`EmptyRecyclerViewItem` is automatically added once the list of items in the adapter is empty.

`EmptyRecyclerViewItem` extends `BaseRecyclerViewItem` and `getRecyclerViewItemType` returns `EMPTY_VIEW_TYPE` (value 200).

## Loading View
The adapter supports a loading state:
```
adapter.setLoading(isLoading)
```
`LoadingRecyclerViewItem` is automatically added once that method is called and a Loading View is displayed.

`LoadingRecyclerViewItem` extends `BaseRecyclerViewItem` and `getRecyclerViewItemType` returns `LOADING_VIEW_TYPE` (value 300).

## How to Use

A class can extend the adapter and implement its abstract methods:
```
class ExampleRecyclerViewAdapter(items: List<BaseRecyclerViewItem>) : ComprehensiveRvAdapter(items) {
    init {
        addHeader()
    }

    override fun getLayoutRes(viewType: Int): Int {
        return when (viewType) {
            HEADER_VIEW_TYPE -> R.layout.example_layout_header_view
            EMPTY_VIEW_TYPE -> R.layout.example_layout_empty_view
            else -> 0
        }
    }

    override fun getItemView(parent: ViewGroup, viewType: Int): View {
        val context = parent.context
        return when (viewType) {
            MY_VIEW_TYPE -> {
                //create your custom view
            }
            else -> throw IllegalArgumentException("View type $viewType not supported!")
        }
    }

    override fun doBindViewHolder(holder: BaseViewHolder, position: Int) {
        val item = getItem(position) ?: return
        val viewItemType = item.getRecyclerViewItemType()
        when (viewItemType) {
            MY_VIEW_TYPE -> {
                //bind your item data to the view
            }
        }
    }

    companion object {
        const val MY_VIEW_TYPE = 10
    }
}
```