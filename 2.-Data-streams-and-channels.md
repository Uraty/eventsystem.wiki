### Data stream definition ###
 
#### Handler binding ####

You can handle data right in a stream definition without writing a separate function.

```C
DataStream(KeyboardInput, int, 7)
{
    int* keyCodePointer = getStreamData();
    keyHandler(keyCodePointer);
		
    int keyCode = getStreamDataValue();
    keyHandler(&keyCode);
		
    bindHandler(keyHandler);
}
```
	
#### Stream without data ####

If you need just to notify about some event without any data inside, you can declare it as event:
	
```C
Event(PowerButtonPressed, 3)
{
    bindListener(toggleDisplaySate);
}
```
	
#### Ordering ####

You can guaruntee, that some events won't be available, before other event has been handled:

```C
OrderedEvent(EventA, 2, defaultGroup) {}
OrderedDataStream(EventB, int, 3, defaultGroup) {}
```
	
You pass the group name as third argument. Let say we have two events, firstly we have received EventB and after EventA. So `handlerEvent(EventA)` will do nothing until `handleEvent(EventB)` is called.
You can specify you own group with next definition: `Group keyboardGroup;`. So events within the defaultGroup will be ordered and events within keyboardGroup will be ordered, but events that belongs to different groups are not ordered.

### Put data in channel ###

You can put data in channel with next construction:

```C
publishData(DataHasCome, double* data) 
{
    *data = ...
}
```
	
All data inside of the brackets is thead safe, so it's not recomended to do something with data pointer outside of the block. If you have just one expression curly brackets can be omitted:

```C
publishData(DataHasCome, double* data) *data = ...
```
	
Pay attantion to that it works only for DataStream and OrderedDataStream. If you want to fire event, you have to use `publishEvent(EventName)` construction.

#### Missing free space situation handling ####

If channel doesn't have enough space for new message, code within blocks won't be executed. If you want to handle this situation you can just write `else` section:

```C
publishData(DataArrived, int* value) { }
else
{
    logError(); // just for example
}
```