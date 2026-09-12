Welcome to the BGP-OWN-COMMUNITY wiki!
<img width="919" height="239" alt="image" src="https://github.com/user-attachments/assets/3d0b7ccb-6b77-4791-9e69-2d3be2dbc25e" />
![

Two Types of Community
- Pre-defined
1.Internet     - Advertise Prefix to all BGP Neighbors
2.No-Advertise - Do not Advertise Prefix to any Neighbors
3.No-Export- Do not Advertise Prefix to EBGP Neighbors but advertise to IBGP
4.Local-AS - Use for BGP Confederation( Do not advertise the prefix from outside SUB-AS.
- OWN
- In this , We perform tagging manually


OWN COMMUNITY
A BGP community is a tag manually attached to a route (prefix) that allows us to identify or categorize it. Other routers or policies can then match on this tag to apply** traffic engineering** actions — **such as adjusting weight, local-preference, or MED, prep-ending the AS-path, or filtering/blocking the route** — without needing to know the actual prefix itself.

How we apply the Manual tagging on the prefix
So, There are two steps to apply the tagging

**1st step - Identification**
     We need to specify the prefix , Using Prefix-list   On which prefix We need to apply the community tag

**2nd Step - Tagging(Set Community)**
        Once Identify the prefix , then add community value , This Community value is 32-bit Number

It generally looks , AS Number:Custom-value
                   AA   :  NN

Both AS Number and Custom value is 16  16 bit number


For example - 100:10 , Where 100 is AS-Number & 10 is custom value


So We can take any custom value between 1 to 65535

=>After add the community tag with prefix , It does not forward community tag automatically , 
             We need to apply the command send-community for the neighbor router then it forward the community value with prefix.

=>Means , Community value will forward to neighbor with route in update message.

Note:- On those community value , We can apply the attributes on that
For ex:- as-path , med , Weight , Local Preference
After add the community value , No need to apply the attributes on prefix directly.

Let’s understand through Lab