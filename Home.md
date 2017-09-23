Welcome to the ValueConsumerDeterminer wiki!

***

ValueConsumerDeterminer library will help you to dynamically bind your list of data with consumers of this data.
Also there are extended modules for Android UI that help you display different entities with different views.

**Structure**

* [Core](https://github.com/zyvpeople/ValueConsumerDeterminer/wiki/Core)
* [RecyclerViewAdapter](https://github.com/zyvpeople/ValueConsumerDeterminer/wiki/RecyclerViewAdapter)
* [PagerAdapter](https://github.com/zyvpeople/ValueConsumerDeterminer/wiki/PagerAdapter)
* [ViewGroup](https://github.com/zyvpeople/ValueConsumerDeterminer/wiki/ViewGroup)

# Gettings started

1. Determine list of data what you want to display

`Cat cat = new Cat();`
`Dog dog = new Dog();`
`List<Object> animals = Arrays.asList(cat, dog);`

2. Create views that are responsible to display these classes. Every view should implement ValueView interface.

`class CatView extends LinearLayout implements ValueView<Cat> {`

    `//Constructor`

    `@Override`
    `public void setValue(Cat value) {`
        `//display value here`
    `}`
`}`

`class DogView extends LinearLayout implements ValueView<Dog> {`

    `//Constructor`

    `@Override`
    `public void setValue(Dog value) {`
        `//display value here`
    `}`
`}`

3. Create factories for these views. Factory should implement ValueViewFactory interface.

`class CatViewFactory implements ValueViewFactory<Cat> {`

    `@Override`
    `public ValueView<Cat> create(Context context) {`
        `return new CatView(context);`
    `}`
`}`

`class DogViewFactory implements ValueViewFactory<Dog> {`

    `@Override`
    `public ValueView<Dog> create(Context context) {`
        `return new DogView(context);`
    `}`
`}`

4. Build ValueConsumerDeterminer object that hold all necessary mapping data by using ValueConsumerDeterminerBuilder class.

`ValueConsumerDeterminer<Object, ValueViewFactory> determiner = ValueConsumerDeterminerBuilder`
                `.create(ValueViewFactory.class)`
                `.withClass(Cat.class, new CatViewFactory())`
                `.withClass(Dog.class, new DogViewFactory())`
                `.build();`

If you forget to add mapping logic - application will crash. To prevent it you can use **.withDefault** methods to provide some default view.
If .withClass is not enough you can use additional methods like **.withReference** and **.withEquality**.

5. Pass ValueConsumerDeterminer to ValueRecyclerViewAdapter. (If you have your own adapter you can use special class for these purposes in your adapter - **RecyclerViewValueConsumerDeterminer**). 

`ValueRecyclerViewAdapter<Object> adapter = new ValueRecyclerViewAdapter<>(determiner);        adapter.setValues(values);`
`recyclerView.setAdapter(adapter);`

6. Run an application and enjoy a result.