Source https://proandroiddev.com/exploring-rxjava-in-android-e52ed7ef32e2

# Reactive Programming

## Definition
**Reactive Programming is a programming paradigm oriented around data flows and the propagation of change** i.e. it is all about responding to value changes. For example, let’s say we define x = y+z. When we change the value of y or z, the value of x automatically changes. This can be done by observing the values of y and z.

Reactive Extensions is a library that follows Reactive Programming principles to compose asynchronous and event-based programs by using observable sequence.

**RxJava is a Java based implementation of Reactive Programming.**
RxAndroid is specific to Android platform which uses some classes on top of the RxJava library.

***

# RxJava Basics
The building blocks of RxJava are:

* **Observable:** class that emits a stream of data or events. i.e. a class that can be used to perform some action, and publish the result.

Example.
` Observable observable = Observable.just("A", "B", "C", "D", "E", "F");`

* **Observer**: class that receivers the events or data and acts upon it. i.e. a class that waits and watches the Observable, and reacts whenever the Observable publishes results.

The Observer has 4 interface methods to know the different states of the Observable.
* _**onSubscribe()**_: This method is invoked when the Observer is subscribed to the Observable.
* **_onNext()_**: This method is called when a new item is emitted from the Observable.
* _**onError()**_: This method is called when an error occurs and the emission of data is not successfully completed.
* _**onComplete()**_: This method is called when the Observable has successfully completed emitting all items.


```java

new Observer() {

            @Override
            public void onSubscribe(Disposable d) {
                System.out.println("onSubscribe");
            }

            @Override
            public void onNext(Object o) {
                System.out.println("onNext: " + o);
            }

            @Override
            public void onError(Throwable e) {
                System.out.println("onError: " + e.getMessage());
            }

            @Override
            public void onComplete() {
                System.out.println("onComplete");
            }
        };
```
## RxJava Operators
Now that we have implemented a basic Observable with an Observer, we can take a look at the different operators in RxJava. Operators allow you to manipulate the data that was emitted or create new Observables.

Operators for creating Observables
* **Create**: This operator creates an Observable from scratch by calling observer methods programmatically. An emitter is provided through which we can call the respective interface methods when needed.

Sample Implementation: The below sample creates an Observable using **Observable.create()** method. The create() method does not have an option to pass values. So we have to create the list beforehand and perform operations on the list inside the onNext() method. The below code will print each item from the list.

```java

 final List<String> alphabets = getAlphabetList();

        /*
         * Observable.create() -> We will need to call the
         * respective methods of the emitter such as onNext()
         * & onComplete() or onError()
         *
         * */
        Observable observable = Observable.create(new ObservableOnSubscribe() {
            @Override
            public void subscribe(ObservableEmitter emitter) {

                try {

                    /*
                     * The emitter can be used to emit each list item
                     * to the subscriber.
                     *
                     * */
                    for (String alphabet : alphabets) {
                        emitter.onNext(alphabet);
                    }

                    /*
                     * Once all the items in the list are emitted,
                     * we can call complete stating that no more items
                     * are to be emitted.
                     *
                     * */
                    emitter.onComplete();

                } catch (Exception e) {

                    /*
                     * If an error occurs in the process,
                     * we can call error.
                     *
                     * */
                    emitter.onError(e);
                }
            }
        });


        /*
         * We create an Observer that is subscribed to Observer.
         * The only function of the Observer in this scenario is
         * to print the valeus emitted by the Observer.
         *
         * */
        Observer observer = new Observer() {
            @Override
            public void onSubscribe(Disposable d) {
                System.out.println("onSubscribe");
            }

            @Override
            public void onNext(Object o) {
                System.out.println("onNext: " + o);
            }

            @Override
            public void onError(Throwable e) {
                System.out.println("onError: " + e.getMessage());
            }

            @Override
            public void onComplete() {
                System.out.println("onComplete");
            }
        };

        /*
         * We can call this method to subscribe
         * the observer to the Observable.
         * */
        observable.subscribe(observer);


```
```
Output:

onSubscribe
onNext: A
onNext: B
onNext: C
onNext: D
onNext: E
onNext: F
onComplete
```
## Defer
This operator does not create the Observable until the Observer subscribes. The only downside to defer() is that it creates a new Observable each time you get a new Observer. create() can use the same function for each subscriber, so it’s more efficient.

Sample Implementation: The below sample creates an Observable using Observable.defer() method. The below code creates an Observable that emits a value.

```java
public class DeferClass {  
  private String value;

  public void setValue(String value) {
    this.value = value;
  }

/*  
 * DeferClass instance = new DeferClass();  
 * Observable<String> value = instance.valueObservable();  
 * instance.setValue("Test Value");  
 * value.subscribe(System.out::println); //null will be printed
 * 
 * Suppose we call the below class and create an Observable,
 * when we call print, it will print null, since value had yet 
 * to be initialized when Observable.just() is called.
 */  
  public Observable<String> valueObservable() {
    return Observable.just(value);
  }
}


public class DeferClass {  
  private String value;

  public void setValue(String value) {
    this.value = value;
  }

/*   
 * Now if we wrap the code inside
 * Observable.defer(), none of the code inside of defer() 
 * is executed until subscription.
 */  
  public Observable<String> valueObservable() {  
    return Observable.defer(() -> Observable.just(value));
  }
}

```

## From
This operator creates an Observable from set of items using an Iterable, which means we can pass a list or an array of items to the Observable and each item is emitted one at a time. Some of the examples of the operators include fromCallable(), fromFuture(), fromIterable(), fromPublisher(), fromArray().

**Sample Implementation:** The below sample creates an Observable using Observable.from() method. The below code will print each item from the array one by one. The order is also preserved.

```java
Observable.fromArray(new String[]{"A", "B", "C", "D", "E", "F"})
                .subscribe(new Observer<String>() {
                    @Override
                    public void onSubscribe(Disposable d) {

                    }

                    @Override
                    public void onNext(String string) {
                        System.out.println("onNext: " + string);
                    }

                    @Override
                    public void onError(Throwable e) {
                        System.out.println("onError: " + e.getMessage());
                    }

                    @Override
                    public void onComplete() {

                    }
                });

```


```
Output:

onNext: A
onNext: B
onNext: C
onNext: D
onNext: E
onNext: F
```
## Interval
This operator creates an Observable that emits a sequence of integers spaced by a particular time interval.

**Sample Implementation**: The below sample creates an Observable using Observable.interval() method. The below code will print values from 0 after every second.

```java
Observable.interval(1, TimeUnit.SECONDS)
                .subscribe(new Observer<Long>() {
                    @Override
                    public void onSubscribe(Disposable d) {

                    }

                    @Override
                    public void onNext(Long value) {
                        System.out.println("onNext: " + value);
                    }

                    @Override
                    public void onError(Throwable e) {
                        System.out.println("onError: " + e.getMessage());
                    }

                    @Override
                    public void onComplete() {

                    }
                });

```


```
Output:

onNext: 0
onNext: 1
onNext: 2
onNext: 3
onNext: 4
onNext: 5
onNext: 6
onNext: 7
onNext: 8
onNext: 9
```

## Just
This operator takes a list of arguments (maximum 10) and converts the items into Observable items. just() makes only 1 emission. For instance, If an array is passed as a parameter to the just() method, the array is emitted as single item instead of individual numbers. Note that if you pass null to just(), it will return an Observable that emits null as an item.

**Sample Implementation:** The below sample creates an Observable using Observable.just() method. The below code will print the entire list in a single emission.

```java
        Observable.just(new String[]{"A", "B", "C", "D", "E", "F"})
                .subscribe(new Observer<String[]>() {
                    @Override
                    public void onSubscribe(Disposable d) {

                    }

                    @Override
                    public void onNext(String[] strings) {
                        System.out.println("onNext: " + Arrays.toString(strings));
                    }

                    @Override
                    public void onError(Throwable e) {

                    }

                    @Override
                    public void onComplete() {

                    }
                });
```

```
Output:

onNext: [A, B, C, D, E, F]
````

>Difference between Observable.from() and Observable.just() — For the same input, if you see the above code, Observable.just() emits only once whereas Observable.from()emits n times i.e. the length of the array, in this case 6.


## Range
This operator creates an Observable that emits a range of sequential integers. The function takes two arguments: the starting number and length.

Sample Implementation: The below sample creates an Observable using Observable.range() method. The below has a starting number of 2 and a range of 5 numbers, so it will print values from 2 to 6.

```java
Observable.range(2, 5)
                .subscribe(new Observer<Integer>() {
                    @Override
                    public void onSubscribe(Disposable d) {

                    }

                    @Override
                    public void onNext(Integer integer) {
                        System.out.println("onNext: " + integer);
                    }

                    @Override
                    public void onError(Throwable e) {

                    }

                    @Override
                    public void onComplete() {

                    }
                });
```

```
Output:

onNext: 2
onNext: 3
onNext: 4
onNext: 5
onNext: 6
```
## Repeat
This operator creates an Observable that emits a particular item or sequence of items repeatedly. There is an option to pass the number of repetitions that can take place as well.

Sample Implementation: The below sample creates an Observable using Observable.repeat() method. The below code will print the same values as the previous range() operator but since the repeat is specified as 2, the same values will be printed twice.

```java
Observable.range(2, 5)
                .repeat(2)
                .subscribe(new Observer<Integer>() {
                    @Override
                    public void onSubscribe(Disposable d) {
                    }

                    @Override
                    public void onNext(Integer integer) {
                        System.out.println("onNext: " + integer);
                    }

                    @Override
                    public void onError(Throwable e) {
                    }

                    @Override
                    public void onComplete() {
                    }
                });

```


```
Output:

onNext: 2
onNext: 3
onNext: 4
onNext: 5
onNext: 6
onNext: 2
onNext: 3
onNext: 4
onNext: 5
onNext: 6
```
## Timer
This operator creates an Observable that emits one particular item after a span of time that you specify.

Sample Implementation: The below sample creates an Observable using Observable.timer() method. The below code will emit only once after a 1 second delay.

```java
Observable.timer(1, TimeUnit.SECONDS)
                .subscribe(new Observer<Long>() {
                    @Override
                    public void onSubscribe(Disposable d) {

                    }

                    @Override
                    public void onNext(Long aLong) {
                        System.out.println("onNext: " + aLong);
                    }

                    @Override
                    public void onError(Throwable e) {

                    }

                    @Override
                    public void onComplete() {

                    }
                });
```




```
Output:

onNext: 0
```
>Difference between Observable.interval() and Observable.timer() — timer() emits just a single item after a delay whereas interval() operator, on the other hand, will emit items spaced out with a given interval.




****