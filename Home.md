**UMKC Student Helper Chatbot**

The basic idea of the project is to design an efficient chatbot that helps the students. The project involves several features like providing directions to different blocks in the campus, class schedule of the student, available timings of the advisors/faculty, various events happening in the campus.

**Project Stack:**

Below are the frameworks used to develop the Chatbot.

- Rasa Stack
- Angular
- Bootstrap (NgBootstrap)

**RASA Stack:**

**RASA stack is an open-source AI tool ** and being an opensource framework, it is easy to customize. In fact, in many cases, Clients do not want to share their data and most of the tools available are cloud-based and provide software as a service. You can&#39;t run them internally in your environment. So, we need to send your data to the third party. With RASA, there is no such issue.  **We can build, deploy or host Rasa internally in our server or environment with complete control on it.**

Rasa comes up with 2 components —

_ **Rasa NLU — ** _a _library_ for natural language understanding (NLU) which does the classification of intent and extract the entity from the user input and helps bot to understand what the user is saying.

_ **Rasa Core — ** _a chatbot _framework_ with machine learning-based dialogue management which takes the structured input from the NLU and predicts the  **next best action**  using a probabilistic model like LSTM neural network.

NLU and Core are independent, and one can use NLU without Core, and vice versa. Though Rasa recommends using both.
![stack](https://user-images.githubusercontent.com/1732922/82764065-353f6580-9dda-11ea-82f6-dab9f2b5ef82.png)

# Rasa architecture:

![](RackMultipart20200523-4-1wmvi7i_html_9c38bd6fe1164130.png)

The following steps have been followed to create a chatbot agent in Rasa:

1. Install Rasa with pip
2. Initialize a New Rasa Project
3. Create NLU Training Data
4. Define Model Configuration
5. Create Stories
6. Define a Domain
7. Train the Model
8. Talk to the Assistant

# File Structure

![](RackMultipart20200523-4-1wmvi7i_html_f13a8e4e6b26f6df.png)

| \_\_init\_\_.py | An empty file required to create a python package |
| --- | --- |
| actions.py | Has methods for custom actions |
| config.yml | Configuration file of NLU and Core models |
| credentials.yml | Connection details for integrating with other services |
| data/nlu.md | The NLU training data (Intents, Entities and Slots) |
| data/stories.md | The stories file (Intents, Actions and Flow) |
| domain.yml | List of all components |
| endpoints.yml | Endpoints details for connecting to channels |
| models/\&lt;timestamp\&gt;.tar.gz | The trained model file |

# data/nlu.md

**## intent:greet**
- hey
- hello
- hi
- hello there
- good morning
- good evening

**## intent:goodbye**
- good afternoon
- cu
- good by
- cee you later
- good night
- bye

**What is NLU.md?**

It contains the data required to train the bot – Intents, Entities and Slots.

- **Utterances** :

Things users say to the bot – sentences in natural language.

e.g: What are the hotels available near me?

- **Intents** :

Intents are the categories which the bot can identify / classify

e.g: What are the hotels available near me?  search\_hotels

- **Entities** 👍 
Key information in an utterance used as arguments to extract answers.
e.g: What are the **hotels** available near **me**?

- **Slots** :
Slots are predefined buckets to control information capturing by the bot.
e.g: What are the **Indian** [_cuisine_] hotels available near me?

# data/stories.md

**## happy path               \&lt;!-- name of the story - just for debugging --\&gt;**

\* greet

  - utter\_greet

\* mood\_great               \&lt;!-- user utterance, in the following format: \* intent{&quot;entity\_name&quot;: value} --\&gt;

  - utter\_happy

**## sad path 1               \&lt;!-- this is already the start of the next story --\&gt;**

\* greet

  - utter\_greet             \&lt;!-- action of the bot to execute --\&gt;

\* mood\_unhappy

  - utter\_cheer\_up

  - utter\_did\_that\_help

\* affirm

  - utter\_happy

What is Stories.md?

- Stories file is used to specify different (if not all possible) flows the user may go through during the conversation with the chatbot.
- It specifies the actions to be taken (or) the templates to send as utterances to the user at each turn.

![conversation_tree](https://user-images.githubusercontent.com/1732922/82764093-720b5c80-9dda-11ea-93d0-3df2ffc72e53.png)

# config.yml

language: en

pipeline:

  - name: &quot;SpacyNLP&quot;

  - name: &quot;SpacyTokenizer&quot;

  - name: &quot;SpacyFeaturizer&quot;

  - name: &quot;RegexFeaturizer&quot;

  - name: &quot;LexicalSyntacticFeaturizer&quot;

  - name: &quot;DIETClassifier&quot;

    epochs: 100

  - name: &quot;EntitySynonymMapper&quot;

policies:

  - name: TEDPolicy

    max\_history: 5

    epochs: 100

  - name: MemoizationPolicy

  - name: MappingPolicy

# Endpoints.yml

action\_endpoint:

  url: &quot;http://localhost:5055/webhook&quot;

# domain.yml

intents:

  - greet

  - goodbye

  - affirm

responses:

  utter\_greet:

  - text: &quot;Hey! How are you?&quot;

    buttons:

    - title: &quot;great&quot;

      payload: &quot;/mood\_great&quot;

    - title: &quot;super sad&quot;

      payload: &quot;/mood\_unhappy&quot;

Putting it together…

![](RackMultipart20200523-4-1wmvi7i_html_5f20f8e7e52e45fa.png)

**Angular:**

**Services:**

We use Angular framework in the frontend to send the messages entered by user to the bot and also to fetch the bot&#39;s response and display to user. To serve this purpose we make use of Angular HttpClient service.
```
import { Injectable } from &#39;@angular/core&#39;;

import { HttpClient } from &#39;@angular/common/http&#39;;

@Injectable()

export class BotDataService {

  public botApiUrl = &#39;\&lt;rasa webhost url\&gt;&#39;

  constructor(private http:HttpClient) { }

  public sendMessage(message: any) {

    // http POST request to send the user message

    this.http.post(this.botApiUrl, message);

  }

  public getResponse(response: any) {

    // http POST request to send the user message

    this.http.get(this.botApiUrl);

  }

}
```
**Router:**

Based on the user query, the bot can respond in several ways, for example a normal text response, an image or any hyperlink(url). Except for url format we display the messages directly in the chat window to the user.

If bot responds to the user query with any url, we make use of angular routing in order to navigate to that page in the background.

Angular Router enables us to build Single Page Applications with multiple views and allow navigation between these views.

The following are the essential parts of angular router.

**Router-Outlet:** It is a directive provided by routing library. Router inserts the component that gets matched based on the current page url which is provided by the bot.

`\&lt;router-outlet\&gt;\&lt;/router-outlet\&gt;`

**Routes and Paths:** We configure different routes in Application Routing Module (app.routing.module).
```
import { NgModule, Component } from &#39;@angular/core&#39;;

import { Routes, RouterModule } from &#39;@angular/router&#39;;

import { ScheduleComponent } from &#39;./pages/schedule/schedule.component&#39;;

const routes: Routes = [

    {

        path: &#39;schedule&#39;,

        Component: ScheduleComponent

    }

];

@NgModule({

  imports: [RouterModule.forRoot(routes)],

  exports: [RouterModule]

})

export class AppRoutingModule { }
```
**Bootstrap:**

In order to make the chatbot application as a responsive once, we make use of Bootstrap.

Bootstrap is the most popular HTML, CSS, and JavaScript framework for web front-end development. It&#39;s great for developing responsive, mobile-first web sites.

**Installing Bootstrap into Angular:**

Once we create a angular application for our chatbot, we can import the bootstrap as a npm package.

`npm install bootstrap jquery –save`

This installs Bootstrap and jQuery into the node\_modules folder within the project directory

Once the packages are installed we need to add the file paths in the angular-cli.json under styles array.
```
&quot;styles&quot;: [

    &quot;styles.css&quot;,

    &quot;../node\_modules/bootstrap/dist/css/bootstrap.min.css&quot;

  ],

  &quot;scripts&quot;: [

    &quot;../node\_modules/jquery/dist/jquery.min.js&quot;,

    &quot;../node\_modules/bootstrap/dist/js/bootstrap.min.js&quot;

  ],
```
**Ng-Bootstrap:**

In addition to bootstrap, we will make use of Ng-Bootstrap module which contains a set of native Angular directives based on Bootstrap&#39;s markup and CSS. It is also available as a npm package and can be installed using following command.

`npm install --save @ng-bootstrap/ng-bootstrap`

Once installed you need to import Ng-Bootstrap&#39;s main module NgbModule from the package @ng-bootstrap/ng-bootstrap.

Add the following import statement to app.module.ts:

`import {NgbModule} from &#39;@ng-bootstrap/ng-bootstrap&#39;;`

Once we import the NgbModule, we can make use of the built-in components of ng bootstrap like Accordion, Alert, Buttons, Carousel, Collapse etc.

# Github location for project:

[https://github.com/srichakradhar/CS5551-Team1-StudentBot.git](https://github.com/srichakradhar/CS5551-Team1-StudentBot.git)

Task tracking on ZenHub:

![](RackMultipart20200523-4-1wmvi7i_html_3408616b372544a.png)

**Project Phase – 2 Increment**

1. **Single Page Application (SPA):**

The SPA page is the one where the user can interact with the Bot in the front end.

![bot](https://user-images.githubusercontent.com/1732922/82764021-e1348100-9dd9-11ea-8be9-11267dfb9a2d.png)

![](RackMultipart20200523-4-1wmvi7i_html_1d2d96e041dcb132.png)

And also, the page includes the basic overview of the functionalities that the bot can perform.

![](RackMultipart20200523-4-1wmvi7i_html_6af04f3da45ecb71.png)

The user can interact with bot by asking several queries related to the services mentioned in the page under services offered section and the bot can respond to the user in several ways like a text response, image or any web site URL from which the user can get more information.

If the response of the bot includes any url as mentioned above, we will display the page in an Iframe in the background and the user can find the additional details if needed.

In order to display the Iframe in the background we created a separate component &quot; **Response Iframe Component**&quot; and it will have a Input property URL which is passed from the chatbot component.

1. We created a developer account in the Google maps and provided the API key for the AgmCoreModule.

1. And we created a separate component for the Maps and added the agm core and direction module directives with the origin and destination values as Input properties and will get these values from the Bot component.

![map](https://user-images.githubusercontent.com/1732922/82764008-c6faa300-9dd9-11ea-8edd-c93e2269f17d.png)

![](RackMultipart20200523-4-1wmvi7i_html_762e53e7c1c10351.png)

**Project Phase – 3 Increment**

## Deploy:
`curl -s get-rasa-x.rasa.com | sudo bash`
reference: [Rasa X](https://rasa.com/docs/rasa/user-guide/how-to-deploy/)

To create your image:

Move your actions code to a folder actions in your project directory. Make sure to also add an empty actions/__init__.py file:

mkdir actions
mv actions.py actions/actions.py
touch actions/__init__.py  # the init file indicates actions.py is a python module
The rasa/rasa-sdk image will automatically look for the actions in actions/actions.py.

If your actions have any extra dependencies, create a list of them in a file, actions/requirements-actions.txt.

Create a file named Dockerfile in your project directory, in which you’ll extend the official SDK image, copy over your code, and add any custom dependencies (if necessary). For example:
```
# Extend the official Rasa SDK image
FROM rasa/rasa-sdk:1.10.0

# Use subdirectory as working directory
WORKDIR /app

# Copy any additional custom requirements, if necessary (uncomment next line)
# COPY actions/requirements-actions.txt ./

# Change back to root user to install dependencies
USER root

# Install extra requirements for actions code, if necessary (uncomment next line)
# RUN pip install -r requirements-actions.txt

# Copy actions folder to working directory
COPY ./actions /app/actions

# By best practices, don't run the code with root user
USER 1001
```
You can then build the image via the following command:

`docker build . -t <account_username>/<repository_name>:<custom_image_tag>`
The `<custom_image_tag>` should reference how this image will be different from others. For example, you could version or date your tags, as well as create different tags that have different code for production and development servers. You should create a new tag any time you update your code and want to re-deploy it.

![rasa_deploy](https://user-images.githubusercontent.com/1732922/82763970-68cdc000-9dd9-11ea-8765-36db4462c772.png)
