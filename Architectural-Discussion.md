# Software Architecture

Architecture precedes design. It describes the "what" of the solution, not the "how." The "how" is left to the implementation. A software architecture document (SAD) has a number of sections. I'll call out a few of them here.

The SAD defines what is meant by software architecture. All of the stakeholders must have the same idea of what this is. It gives the problem background and describes the solution at a high level. Again, so that everyone has the same understanding of the problem and the proposed solution. The SAD shows how the architecture maps back to the requirements. It discusses how the architecture supports the various quality attributes, such as availability and performance. There is a discussion on system documentation and possibly, the development environment. There is a discussion on the different views of the system. The various components and their relationships, the component view. Where the components run, the operating environment view. How users interact with the system, the operational view.

Constraints may be described here. If there are corporate standards on databases and programming languages, those are described in the SAD.

Obviously, a SAD is created for systems of some significance. Our project is not one of those. I mention software architecture so that we have an understanding of what it is and its value in software development. The software architecture diagram shown below should suffice in this instance. It is similar to the one shown in lecture 10. It should be sufficient for our purposes and needs no further elaboration.

![image](https://github.com/user-attachments/assets/2c92066d-3ec6-49d9-a144-4c1bc7cce3da)

During the design phase, you may discover that the architecture is deficient in some manner. Generally, once the SAD has gone through its approval cycle, it is not modified during later phases of the project. A deficiency in the SAD may have multiple causes, such as incomplete domain knowledge or a misunderstanding of a requirement. When this happens, revisit the SAD. Take this opportunity to focus on the how, why and what of the deficiency. How was this missed? Why is it important? What should change in the SAD to include it? Address the issue completely. Verify other portions of the document are complete before returning to the design phase.

# To Sign-On or Not to Sign-on?

Users sign on to an application for a number of reasons. Protecting the application and its data is the big one. Signing on to an application running on a server makes all kinds of sense. The server uses the sign on credentials to determine access to resources controlled by the server. The server can host many applications and provide services to many users. Generally, it is the application's responsibility to control access to resources within the application. Today, we have servers that host many applications but for a single user - mobile devices. These devices may be shared but that is not common in Western culture. Users sign on to these devices in different ways. This sign-on provides the security protection. There is little need for applications to protect themselves in this environment. That is, if the application is entirely local to the device. If the application accesses remote resources, then a sign on would be required.

After that preamble, I've chosen not to implement a sign-on to the application. My thinking is that this app will run on a mobile device, Leo's cell phone. The app is secured in the manner used by Leo to access his phone.

A fair question is: What does this do to the object model? What is the originating object that other objects stem from? In this instance, the app is the originating object. The object diagram will show this in more detail.

# Learning

The architecture and design documents are learning tools. When new developers are brought on to the team, they should start with these documents. They provide both the high level and detailed view of the system. They are not one and done documents. I've already mentioned that the architecture document should not change much. The design document has more opportunity for change. Developers may have an "a ha" moment when writing the code and devise a much better approach to an aspect of the problem. The design document must be updated. The updates benefit future developers and current team members. The current team may see how this new approach can be used in other portions of the system.

New team members should read, consider and question these documents to ensure they have a solid understanding of the system before making any changes. I can tell you from experience what happens when this learning has not taken place and updates are made. The outcomes are not pretty!