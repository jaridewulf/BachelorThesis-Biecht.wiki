# Rejected Concepts

## Squad health check
Na elk project een vragenreeks van x-aantal vragen/stellingen
Door middel van een happy, sad, neutraal gezichtje beoordelen wat je stemming was bij deze stelling

Aan de hand van de antwoorden wordt dan een probleem gelocaliseerd en wordt er samen naar een oplossing gewerkt.

Ik denk dan aan een online omgeving waar je dan jouw kaartjes op een stapel kan slepen. In deze kamer wordt de feedback besproken.

Dit kan ook doorgetrokken worden naar een echte omgeving waar die kaartjes fysiek gebruikt kunnen worden.

Als mensen niet meer anoniem wensen te blijven kunnen ze kiezen om hun identiteit bekend te maken.

In een online omgeving kan er anoniem nog tekst bij worden toegevoegd.

## AI facial expression detection
Er wordt een camera opgesteld in een ruimte waar mensen binnen/buiten gaan. Deze leest de gezichtsuitdrukking van de mensen en wijst dan een "happiness"-score aan.

Deze camera kan ook aan specifieke standen/exposities gezet worden zodat we de gemoedstoestand bij verschillende delen in een ruimte kunnen detecteren en kijken waar mensen welke emotie bij voelen.

Ook aan de uitgang kan dan een camera geplaatst worden om te kijken of de mensen meer tevreden naar buiten komen dan toen ze de plaats betreden hadden.

## Voting systeem
Mensen krijgen bij het betreden van de venue een rfid-kaart met een unieke, maar niet persoonlijke code. Dit zorgt er nog steeds voor dat alles anoniem kan gebeuren.

Deze kaart kunnen ze gebruiken om te stemmen (scannen bij bepaalde zaken/standen) wat hun gemoedstoestand is bij dat deel van de ruimte.

Het rfid gedeelte wordt gebruikt om duplicate stemmen tegen te gaan zodat beheerders van een bepaalde stand de data niet kunnen manipuleeen en dus een vertekend beeld geven.

Bij het verlaten van de zaal wordt er gevraagd om de kaart te deposeren in een doos.

## Physical confession
### [Facial tracking](https://www.youtube.com/watch?t=174&v=M8NNytHysVg&feature=youtu.be)
Maak gebruik van gezichtsherkenning om zo de emoties op een gerendered gezicht weer te geven.

### [AI Voice changer](https://www.youtube.com/watch?v=JQ8H0pjcrNc&t=92s)
Maak gebruik van een stermvervormer. Denk niet aan een robot-stem, maar AI die een andere stem gaat gaan gebruiken. Zo komt het gesprek natuurlijker over.

### Setup
De biecht zou er anders uit zien dan de bestaande biechtstoelen die we nu kennen om real-life contact te vermijden. Dit helpt nog meer met het behouden van de anonimiteit. Zie schets.

### Soundproofing
Door middel van geluidsissolatie en white noise kunnen we eventuele overlappingen in de stemvervormer opvangen zodat er zeker niet geweten wordt wie er zich aan de andere kant van de biecht bevindt.

### See eachother
Voelen beide partijen zich comfortabel met elkaar en willen ze de anonimiteit verbreken? Dan kan dit door beiden in te stemmen hier op. Indien dit zich voordoet gaat de stemvervormer weg en verstuurd de webcam een live feed.

### Online variant
Dit alles kan worden omgezet naar een online variant zodat mensen nog steeds hun frustraties kunnen uiten. Denk bijvoorbeeld aan telewerkers die niet vaak op kantoor zijn.

#### Feedback from client
Naar welk deel gaat uw persoonlijke voorkeur?
Moet de installatie makkelijk verplaatsbaar zijn of blijft deze op een vaste plaats staan? ZIEN WE WEL
Is er internet voorzien op de plaatsen waar de installatie zal komen te staan? JA
Kan er eventueel aan testing/user feedback gedaan worden tijdens de loop van het project? JA
Nog specifieke vereisten uitgenomen het aantal nu op de lijst? VUL GERUST AAN
Moet er rekening gehouden worden met een bepaalde stijl? UW STIJL met mijn goedkeuring
Is het de bedoeling dat de introductie/aansprekingen formeel of informeel zijn tegenover de gebruiker?
                       FORMEEL ? afhankelijk van concept
Worden er wekelijkse stand-ups gedaan? Hoe veel keer per week? mail me hiervoor
Vallen deze stand-ups via Teams voor of op locatie? beide
Wat is het budget voor dit project? Afhankelijk , IDC & IPO
Welk (werk)materiaal is er ter beschikking voor dit project? atelier IPO

### Concept abstract
A sound-proof physical confessional where employees and/or employers can talk anonymously to each other while still being able to express emotions.

The emotions can still be captured through the use of facial tracking and real-time AI voice changing this will then be shown on a screen inside the confessional.

### Inspiration
#### [V-tuber](https://www.youtube.com/watch?v=5pciLZ8ffPY)
#### [AI voices](https://www.youtube.com/watch?v=Rm4pR4M6kgo)

### Goals
- Make people understand each other's, this way so that they can take people's feelings in account. 
- A more pleasant working atmosphere
- Everyone's point of view is listened to

### HMW
How might we set up conversation for employees and/or employers to talk about personal business or annoyances in the company and show understanding for it?

### Tech research
#### Communication
To send the rendered avatar and AI-modified voice from one client to another, you'll need to implement real-time communication between clients. There are several technologies you can use for this purpose, depending on your specific requirements and preferences:

WebSockets:
Description: WebSockets provide a full-duplex communication channel over a single, long-lived connection. They are well-suited for real-time applications and enable bidirectional communication between clients.
Implementation: Use a WebSocket library or framework on both the server and client sides. Popular choices include Socket.IO, ws (a Node.js WebSocket library), and Django Channels (for Django applications).
WebRTC (Real-Time Communication):
Description: WebRTC is a powerful open-source project that enables real-time communication between web browsers and mobile applications. It is commonly used for video chat and other real-time applications.
Implementation: Implement WebRTC on both the sender and receiver sides. Libraries like SimpleWebRTC and PeerJS can simplify the integration of WebRTC into your application.
HTTP/2 or HTTP/3:
Description: While traditional HTTP requests can be used, HTTP/2 or HTTP/3 with multiplexing capabilities can provide efficient and concurrent data transmission, reducing latency.
Implementation: Set up a server that supports HTTP/2 or HTTP/3, and use AJAX or Fetch API on the client side to make requests. This approach may not be as suitable for real-time scenarios as WebSockets or WebRTC.
Messaging Middleware:
Description: Use messaging middleware systems like MQTT, RabbitMQ, or Apache Kafka to facilitate communication between clients. These systems are often used for scalable and distributed messaging.
Implementation: Set up a messaging broker and integrate client libraries or SDKs to handle communication. This approach is more complex but can be beneficial for scalability.

Implementation Steps:
The client that generates the rendered avatar and AI-modified voice sends this data to the server.
The server broadcasts or relays this data to the target client(s) using the chosen communication technology.
The receiving client processes the data and renders the received avatar and voice.
Considerations:
Ensure security measures are in place, especially when dealing with real-time communication between clients.
Evaluate the latency and reliability of the chosen technology based on your application requirements.
Implement proper error handling and fallback mechanisms, especially for scenarios where real-time communication might be interrupted.

Choose the technology that best aligns with your application's requirements and the trade-offs you are willing to make in terms of complexity, latency, and scalability. WebSocket or WebRTC are often preferred for real-time and bidirectional communication in interactive applications.

1. Server-Side Processing:
Receive Data from Clients:
Use a technology like WebSockets or HTTP to receive the facial expression data and voice data from the clients.
Facial Mapping and Voice Modification:
Implement the facial mapping and AI voice modification logic on the server using the technologies discussed earlier.
Render Avatar and Modified Voice:
Use the processed facial data to render the avatar.
Apply the AI-modified voice to the audio data.
Send Rendered Data to Clients:
Send the rendered avatar and modified voice data back to the clients.

2. Client-Side (Raspberry Pi):
Capture Facial Expression Data:
Use the Raspberry Pi's camera to capture facial expression data.
Send Data to Server:
Send the captured facial expression data to the server using WebSockets or HTTP.
Receive Rendered Data:
Receive the rendered avatar and modified voice data from the server.
Render Avatar and Play Modified Voice:
Use the received data to render the avatar on the Raspberry Pi.
Play the modified voice on the Raspberry Pi's audio output.

Technologies:
WebSockets:
Use WebSockets for real-time bidirectional communication between the Raspberry Pi and the server. This allows efficient transmission of data.
Server-Side Technology:
Choose a server-side technology stack based on your familiarity and the requirements of your application. Node.js, Django, Flask, or any other suitable framework can be used.
Facial Mapping and Voice Modification:
Implement facial mapping using libraries like face-api.js or OpenCV on the server. Use AI voice modification libraries or services for modifying the voice.
Data Serialization:
Serialize and deserialize data between the client and server, possibly using JSON or another lightweight format.
Audio Playback on Raspberry Pi:
Use a suitable audio library on the Raspberry Pi, such as Pygame or other Python audio libraries, for playing the modified voice.

Considerations:
Latency: Depending on the network conditions and processing time, there might be some latency in rendering and playback. Optimize the server-side processing for low latency.
Security: Implement secure communication channels, especially if the data being transmitted includes sensitive information.
Scalability: Consider the potential scalability requirements, especially if the number of clients increases. Ensure that your server architecture can handle concurrent connections.

This architecture allows you to leverage the server's computational power for rendering, making it more feasible for resource-constrained devices like the Raspberry Pi.

#### Facial Mapping
Real-time facial mapping in a web app involves tracking and mapping facial features and expressions in live video streams from a user's camera. This technology has various applications, including augmented reality, virtual avatars, facial filters, and more. Here are some key components and considerations for implementing real-time facial mapping in a web app:

Components:
Face Detection:
Use face detection algorithms to locate and identify faces in a video stream.
Libraries like face-api.js, clmtrackr, and TensorFlow.js can be utilized for this purpose.
Facial Landmark Detection:
Once a face is detected, employ facial landmark detection to identify key points on the face, such as eyes, nose, mouth, etc.
Tools like face-api.js, OpenCV.js, and Dlib are popular for facial landmark detection.
3D Facial Mapping:
To create a realistic mapping of facial features, you may use 3D facial mapping techniques. This involves creating a 3D model of the user's face based on the detected facial landmarks.
Three.js is a powerful 3D graphics library that can be used for this purpose.
WebGL for Graphics Rendering:
Utilize WebGL for efficient rendering of 3D graphics in the web browser.
Three.js, Babylon.js, and A-Frame are popular WebGL frameworks.

Implementation Considerations:
Real-time Processing:
Achieving real-time performance is crucial for a seamless user experience. This requires optimizing algorithms and leveraging hardware acceleration when available.
Device Compatibility:
Ensure that the facial mapping works across a range of devices, including desktops, laptops, and mobile devices. Consider the varying processing power and camera capabilities of different devices.
Privacy and Security:
When working with facial data, prioritize user privacy and security. Inform users about data usage, obtain consent, and avoid storing unnecessary facial information.
User Experience:
Provide a user-friendly experience. This includes smooth tracking of facial expressions, minimal latency, and realistic rendering of facial features.
Testing and Optimization:
Thoroughly test the facial mapping functionality across different browsers and devices. Optimize the performance to handle varying hardware capabilities.

Examples of Real-time Facial Mapping in Web Apps:
Snapchat Filters:
Snapchat uses real-time facial mapping to apply dynamic filters and effects to users' faces.
Virtual Makeup Try-Ons:
Beauty apps use facial mapping to allow users to virtually try on different makeup products in real-time.
Virtual Avatars:
Gaming and virtual meeting platforms use real-time facial mapping to create animated avatars that mimic users' facial expressions.


Implementing real-time facial mapping in a web app requires a combination of computer vision, graphics rendering, and optimization techniques. Keep abreast of advancements in libraries and frameworks to leverage the latest technologies for the best user experience.

##### Inspo
https://readyplayer.me/
https://www.youtube.com/watch?v=Sv05KZv9Lu0
https://github.com/ganeshsar/Ganz-VTuber-Framework-Unity

##### Here's a general outline of how this can work:
Client-Server Architecture:
The client (e.g., Raspberry Pi, user's device) captures the video stream from the camera.
The video stream is sent to a server for processing.
Server-Side Processing:
The server performs the resource-intensive tasks such as face detection, facial landmark detection, and potentially 3D facial mapping.
High-performance servers with GPUs can be employed for faster computation.
Data Transmission:
The processed facial data or the modified video stream is sent back to the client.
This could be done using a WebSocket for real-time communication or through a series of HTTP requests.
Client Rendering:
The client receives the processed data and renders the final result for display to the user.
Advantages:
Computational Power: Servers typically have more computational power than individual client devices, enabling the use of more sophisticated algorithms and models.
Scalability: Centralizing processing allows for easier scalability, as you can scale server resources to handle increased demand.
Considerations:
Latency: Depending on the speed of the internet connection and the distance between the client and server, there might be added latency. Optimization techniques and efficient data transmission protocols can help mitigate this.
Privacy and Security: Ensure that facial data is handled securely and with proper privacy considerations, especially when transmitting data between client and server.

This approach is suitable for applications where the client device doesn't need to handle the heavy computational load itself, making it especially useful for lightweight devices like the Raspberry Pi. The trade-off is increased network usage and the potential for added latency, but this can be managed with careful consideration of the application requirements and optimizations.

#### Voice Changer
1. Server-side AI Voice Changer:
Technology:
Deep Learning Frameworks: You can use deep learning frameworks like TensorFlow or PyTorch to train a model for voice modification. There are pre-trained models and projects available that you can use or adapt for your specific needs.
Cloud Services: Platforms like Google Cloud and Microsoft Azure provide APIs for voice-related tasks. Google Cloud Text-to-Speech or Azure Speech Service could be used for generating modified voices.
Implementation:
Set up a server to handle voice modification requests.
Integrate the trained model or use cloud services to modify the user's voice.
Send the modified audio back to the client for playback.
Pros:
Can handle complex voice modification tasks.
Centralized control and management.
Cons:
May introduce latency due to server communication.
Requires server infrastructure and maintenance.

2. Client-side AI Voice Changer:
Technology:
WebAssembly (Wasm): Compile AI voice changer models to Wasm for efficient client-side execution.
JavaScript Libraries: Use JavaScript libraries that leverage pre-trained models for voice modification.
Implementation:
Include the AI voice changer model in your web app.
Process the user's voice locally on the client's device.
Play back the modified voice.
Pros:
Lower latency as processing is done locally.
Can work offline once the model is loaded.
Cons:
Limited by the computational power of the client's device.
Requires careful management of resources to avoid performance issues.
Tips:
Consider the size of the AI model, especially if you choose a client-side approach, as large models might affect the user experience.
Evaluate different pre-trained models or cloud services to find the one that best fits your requirements in terms of voice quality, naturalness, and ease of integration.

Remember to adhere to ethical considerations and user privacy when working with voice data. Always inform users about the voice modification feature and obtain appropriate consent.

##### Inspo
https://webrtc.github.io/samples/src/content/insertable-streams/audio-processing/
https://themetavoice.xyz/
https://www.voicemod.net/
https://speechify.com/

### Recording
Server-Side Recording:
Video Recording:
Use a video recording library or tool to capture the rendered avatar as a video stream on the server.
Libraries like FFmpeg or software like Open Broadcaster Software (OBS) can be used for this purpose.
Audio Recording:
Use an audio recording library or tool to capture the modified voice as an audio stream on the server.
For example, you can use FFmpeg or other audio recording libraries.
Save Recorded Files:
Save the recorded video and audio files to a specified location on the server.
Metadata and Indexing:
Optionally, store metadata and indexing information for each recording, such as timestamps, user IDs, or any relevant details.

Client-Side Playback and Download:
Retrieve Recordings:
Implement a mechanism on the client side to request and retrieve recorded files from the server.
Playback:
Use appropriate multimedia libraries on the client side to play back the recorded video and audio.
Download:
Provide an option for users to download the recorded files if needed.

Considerations:
Storage Management:
Implement a strategy for managing and purging recorded files to avoid excessive storage usage.
File Formats:
Choose appropriate file formats for video and audio that are suitable for your application and playback requirements.
Permissions and Access Control:
Implement proper permissions and access control mechanisms to ensure that only authorized users can access and download recordings.
Data Privacy:
Be mindful of data privacy and compliance considerations, especially if recordings involve personal or sensitive information.
Scalability:
Consider the scalability of your recording system, especially if the volume of recordings is expected to be high.

Example Workflow:
A user initiates a request on the client, triggering the facial mapping and voice modification on the server.
Simultaneously, the server records the rendered avatar and modified voice.
The recorded files are stored on the server.
The server sends the processed data (avatar and voice) back to the client for real-time rendering.
The client can request and retrieve recorded files from the server for playback or download.


### Translation
1. Server-Side Translation:
Choose a Translation Service:
Select a cloud-based translation service such as Google Cloud Translation API, Microsoft Azure Translator, or IBM Watson Language Translator.
Set Up Service Credentials:
Obtain API keys or access tokens from the chosen translation service to authenticate your server when making translation requests.
Implement Server-Side Translation:
Use the translation service's API to integrate translation logic into your server. When receiving text data for rendering, trigger translation before processing.
Send Translated Data to Clients:
Send the translated text along with other processed data (avatar, voice) back to the clients.
2. Client-Side Handling:
Receive Translated Data:
On the client side (Raspberry Pi or other devices), receive the translated text along with the avatar and modified voice.
Display Translated Text:
Integrate the translated text into your user interface, whether it's displayed as subtitles or incorporated into the avatar communication.
Considerations:
Language Detection:
Some translation services offer language detection. You might want to detect the input language automatically before translating.
Multilingual Support:
Ensure that your application supports multiple languages both in the user interface and in the translated content.
Handling Delays:
Be aware that translation services may introduce some latency. Consider asynchronous processing to avoid delays in rendering.

Example Workflow:
User speaks or enters text in one language on the client.
The client sends the text data to the server.
The server detects the language or uses the specified language and translates the text using the translation service.
The server combines the translated text with the processed avatar and modified voice.
The server sends the integrated data back to the client.
The client displays the translated text along with the rendered avatar and voice.