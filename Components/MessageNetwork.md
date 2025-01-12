# Summary
This page takes an indepth look at how the MessageNetwork is implemented.

### Classes Covered
1. MessageNetwork
2. MessageNode
3. Message

### Class Diagram
[[/images/Simple_MessageNetwork_Diagram.png]]

### In-depth Knowledge

#### General Idea
The message network is a publish/subscribe communication model. A Message publisher adds a message to the Message Network. A Message Subscriber subscribes to Message Topics. The Message Nework will then disseminate all of the messages in the Network to the subscribers of that Message.

The message network contains the following data structures:
1. Subscriber List
    - std::multimap< Message::ID, MessageNodeInfo > mSubscriberList;
2. UnSubscriber List
    - std::multimap< Message::ID, std::string > mUnsubscribeList;
3. Message Queue
    - std::queue< std::unique_ptr< Message > > mMessageQueue;

##### Message Publishers
To be a Message Publisher your class MUST inherit from the Message Node Class. The Message Node Class constructor MUST BE GIVEN a pointer to the MessageNetwork object that it wants to be apart of. 

The Message Publisher constructor should do the following for best practice:
1. Set the publisher name that best represents the MessageNode
2. Create the Messages that this node intends to Publish
    - Note these should be specific messages that inherit from the Message class. For example, If I wanted to create a PlayerActionMessage. I would inherit from the Message Class.
    - These messages should be stored as unique pointers in the class as well

3. Then whenever the Publisher intends to send a message. Just invoke the MessageNode::send function. Below is an example
```
std::unique_pointer< PlayerActionMessage > playerAction(Message::ID::PlayerActionMessage);
send(playerAction.get());
```

##### Message Subscribers
To be a Message Subscriber your class MUST inherit from the Message Node Class. The Message node class constructor MUST BE GIVEN a pointer to the MessageNetwork object that it wants to be apart of.

IMPORTANT NOTE: The MessageQueue OWNS the message pointer, meaning when the MessageQueue is cleared every iteration, so does the memory for that message. So when a subscriber receives the message via onNotify it CANNOT save that message for future use. If you wish to store and use it for later, you have to clone the message. Otherwise, you will segfault.

The Message Subscriber Constructor should do the following for best practice:
1. Define the Message IDs it wants to subscribe to by using the MessageNode::subscribeTo function
    - Example, MessageNode::subscribeTo(Message::ID::PlayerActionMessage);
2. Then invoke the MessageNode::registerSubscriberMessages function to register this node with the network.
3. Implement the virtual MessageNode::onNotify(Message* message) function. 
    - When the subscriber receives a message, it will call this function. This function will need to check what kind of message it received by dynamically casting it to the messages that it subscribes to.

##### Unsubscribing to Messages
If a subscriber wishes to unsubscribe from a certain message. It needs to call the MessageNode::notifyUnsubscribe(Message::ID messageID) function and it will forward the request to the MessageNetwork. Note that this is only a request, it does NOT unsubscribe the message immediately. The network will fulfill any unsubscribe request after disseminating all the messages by using the MessageNetwork::unSubscribe() function.