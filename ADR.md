ADR

***
Context:
Implementation of beautiful, intuitive and minimalistic websites is tricky, icon design is either costly or takes time.

Decision:
Use influence and icons from Google's material design and React icons. 

Reasoning:
Instead of designing our icons ourselves, which takes time and effort as well as some design software knowledge which none of us had in the team, we use React icons and Google's material design for clean and minimalistic implementations. They can be simply imported in the react header and are very easy to access.

***
Context:
CSS styles can be tricky to implement from scratch and responsive web-development is absolutely necessary, but very time consuming. 

Decision:
Instead of implementing css classes ourselves, for the styles that are re-used in different places, we decided to use https://tailwindcss.com/ in our application.

Reasoning:
There were different factors that led us to choose tailwindcss:

Flexibility: There is a large library of pre defined, responsive css classes available that you can call at your convenience just like any other defined css class.

Ease-of-use: Tailwind is easy to use and easy to install, the setup took around 10 minutes. 

***
Context:
We have several options available, including Angular, Vue, and React.

Decision:
After evaluating our options, we have decided to use React for front-end development.

Reasoning:
There were several factors that led us to choose React:

Declarative Programming: React's declarative approach to programming makes it easy to create complex user interfaces with minimal code. This can save development time and make it easier to maintain and update the codebase.

Virtual DOM: React's virtual DOM allows for efficient updates and rendering of the user interface, which can improve performance and reduce the amount of code required.

Large Community: React has a large and active community of developers who contribute to its development, offer support, and share knowledge. This provides an opportunity for our team to leverage the community's expertise and collaborate with other developers to solve problems and improve our application.

Component-Based Architecture: React's component-based architecture allows for modular and reusable code, which can make it easier to develop and maintain the application. It also provides a clear separation of concerns between different parts of the application.

Flexibility: React can be used with a wide range of technologies and platforms, making it a flexible choice for development. It can also be used for both web and mobile application development.
***

Context:
Decision for Typescript or Javascript, because these can both be used in React development.

Decision:
We decided to not restrict ourselves to one or the other, but let the decision up to the individual development

Reasoning:
Due to the minimal amount of time (four 1-week long sprints) and the small scope of the project, we decided not to put an extra burden on developers to enforce typescript (which has some advantages due to being typed like optional static typing or type Inference, which gives some of the benefits of types, without actually using them) so that we can use more time to develop features.

*** 
Context:
We are a team of developers working on a new web application and need to decide on a design and prototyping tool to use. We have several options available, including Sketch, Adobe XD, and Figma.

Decision:
After evaluating our options, we have decided to use Figma for design and prototyping.

Reasoning:
There were several factors that led us to choose Figma:

Collaborative Features: Figma has a wide range of collaborative features that allow multiple team members to work on the same project simultaneously. This can improve communication, reduce errors, and increase efficiency.

Cross-Platform Compatibility: Figma works on both Windows and Mac operating systems, as well as in a web browser. This makes it easy for team members to access and work on the project from different devices.

User-Friendly Interface: Figma has an intuitive and user-friendly interface that makes it easy to learn and use. This can save time and reduce the learning curve for team members who are new to the tool.

Prototyping Capabilities: Figma has built-in prototyping capabilities that allow designers to create interactive prototypes quickly and easily. This can improve communication and understanding between the design and development teams.

Third-Party Integrations: Figma can integrate with a wide range of third-party tools, including development tools, project management tools, and collaboration tools. This can improve workflow and collaboration between different teams and tools.

