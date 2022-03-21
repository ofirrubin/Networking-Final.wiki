Welcome to the Networking-Final wiki!


Networking course final project - Messenger over TCP & File Transferring over UDP

# Features

### Over the Messenger system


* Live interaction with online users

* Direct Message to users

* Broadcast to all online users

* View list of files available for download

### Over the File Transferring system


* Versatile file requests (partial requests, adjustable window size, dynamic requests)

* Full file download

* Frame verification using MD5

* Bytes-based headers


### Using File Transferring Clients:
* Reliable - Using frame verification, damaged or missing frames are handled.
* Fast - Using small headers, Client based calculations over UDP.

Client Protocol Versions:
* Frame-by-Frame: A single instance of file request handling, handling frame until received properly. Do not skip missing or damaged frames.

* Parallel-Framing: Dynamic number of file request instances, allowing each instance to handle a group of frames at parallel (at background, using threads). Each instance is referred as an agent and responsible for the reliability of the data. The Parallel-Framing is based on the Frame-by-Frame client (overwriting "file-received event") thus each agent benefits from the Frame-by-Frame advantages.

# File Transferring Structure

## What are the options?
* Server-based: The server has information of each file request download, making it as the network CC & Window size controller.
* Server-Client based: Implementation may vary but basically TCP-like where both sides control the network elements, knowing what data to send, where at, window size etc.
* Client-based: The server has no information over the request received in the past, it doesn't save client & request information. The responsibility is passed to the client side, the client controls the network elements.

## The chosen structure
I chose to create client-based server, each client is responsible for it's requests.
The server receives the minimal information about the request and sends relatively short header describing the payload.

## Why I chose the structure
In many cases in the real-world companies would prefer Server-Client or Server based structure; Allowing them to control and make sure the client receives the best results with their API / Services.

In many cases, it is better for the calculation to be done in both client and server or in server only as it results a more accurate and faster results.

Since I had many ideas for the protocol, the way to actually adjust the network elements (CC, Window size etc.) I wanted to create something versatile that allows creating many versions for protocol comparison quickly. 

I created many temporary versions with different ideas for not only control the the network elements but also making it more reliable and add features while working on the client side only.

Allowing many features to be added:
* Partial file downloads (can be useful in textual files)
* Puase a request
* Resume downloads from disk (even with new clients)
* Parallel-Framing protocol that allows multiple request processing at the background

And others features to be added in the future such as verify and fix files (not implemented).

In addition, by making the client choose the network element the server uses less resources, allowing more users to use it.

# The client protocol I chose to submit 

I submitted Frame-by-Frame version since it had better results in small files as requested in the assignment.
As you can see in the featured graphs below, for small files the time it takes to unite the frames in is much more substantial in the smaller files, thus not worth it.
As it seems in my testing, even with packet-loss simulating in Ubuntu - the Frame-by-Frame attitude is faster.

# Clients Protocol Graph

### Comparing number of agents to time in each file size case, 1 agent is essentially Frame-by-Frame, 2 agents or more are based on Parallel-Framing, Result is 5 times average result

10KB:
![10KB txt - 5 times average](https://user-images.githubusercontent.com/45829637/159366766-2e913fc6-9209-409d-beac-a8e9c2522696.png)


1MB:
![1MB txt - 5 times average](https://user-images.githubusercontent.com/45829637/159366906-1cd4c229-45b4-4090-8f1d-db93c815d42e.png)

20MB:
![20MB txt - 5 times average](https://user-images.githubusercontent.com/45829637/159366943-5a3cb369-2871-4cfd-ad30-737adae47a7b.png)



# Conclusion:

In a perfect world where I would actually want to use this program, I would use file-size request to define the client "Protocol".
The choice of the client to submit done minutes before deadline; I chose to describe to the choice of the client protocol at the online-test because I couldn't submit the graph On the one hand, Frame-by-Frame is a simple method.
On the other hand, seems like although Parallel-Framing has presumable has the same reliability - for the purpose of this project, having a more complex system doesn't gives a better result.



