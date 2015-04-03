What follows is a list of (currently) subscribe-able event types, each with a small code example of how to "connect" a listener (`Delegate`) to said event type.

## InternalException (-1)

```C#
myRoom.EventManager.ConnectListener(EventType.InternalException, new Action<Exception>(ex =>
{
    // Do stuff.
}));
```

## MessagePosted (1)

```C#
myRoom.EventManager.ConnectListener(EventType.MessagePosted, new Action<Message>(newMessage =>
{
    // Do stuff.
}));
```

## MessageEdited (2)

```C#
myRoom.EventManager.ConnectListener(EventType.MessageEdited, new Action<Message, Message>((oldMessage, newMessage) =>
{
    // Do stuff.
}));
```

## UserEntered (3)

```C#
myRoom.EventManager.ConnectListener(EventType.UserEntered, new Action<User>(user =>
{
    // Do stuff.
}));
```

## UserLeft (4)

```C#
myRoom.EventManager.ConnectListener(EventType.UserLeft, new Action<User>(user =>
{
    // Do stuff.
}));
```

## MessageStarToggled (6)

```C#
myRoom.EventManager.ConnectListener(EventType.MessageStarToggled, new Action<Message, User, int, int>((message, user, starCount, pinCount) =>
{
    // Do stuff.
}));
```

## UserMentioned (8)

```C#
myRoom.EventManager.ConnectListener(EventType.MessageStarToggled, new Action<Message>(message =>
{
    // Do stuff.
}));
```
