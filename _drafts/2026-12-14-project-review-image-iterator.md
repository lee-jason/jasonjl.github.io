---
layout: post
title: "Project Review: Image Iterator"
date: 2026-12-14 08:00:00
media: "image-iterator-hero.png"
categories: projects
---

UncappedPotential is no stranger to using generative AI in fulfilling whatever task we needed to fulfill. It become quickly apparent to us that these models were incredibly impressive but their harnesses that they were in were much of an afterthought. We saw an opportunity to make a mark in the tooling space around these generative models and sought out to make an interface around image generation such that users can easily generate and fine tune the image they want without too much fuss around file or workspace management. I was the sole engineer on Image Iterator and babied it at my time at Uncapped.

## Image generation workflows

The original goal was straightforward. Given a textbox and a blank slate, be able to generate images and have them appear on your workspace. After generation, be able to edit the image with an image editing model.

## V1 Origin

{% include img.html page=page name="image-iterator-v1.png" %}

V1 initially supported the concept of isolated image generation sessions around Files, a textarea and an image grid hooked up to one image generation model and one editing model.

Initially image lineage was tracked directly from image to image with a table literally called ImageToImage. The File kept track of which image was currently being iterated on. If the src_image on the File was null then we display the new generation view, of it was filled with an image, then we show the iterate on image view.

The generation backend wrapped a call to an asynchronous external image generation provider. The endpoint first synchronously creates a 'shell' of an Image record that signals image generation intent. This record will ultimately be filled in by the asynchronous call with the image payload at some future point. A celery worker running on gevent picks up the task to run the generation and triggers the call. The event loop strategy of our celery-ai workers means that we can run thousands of concurrent generation requests due to most of the call waiting on the provider to return with a response.

The front-end running on SWR would periodically poll for the latest status if the intent record is still seen as loading. Eventually the call to the provider returns and the image is saved against the intent record. The front-end finally loads the latest intent now with the image and renders it and stops polling.

## More models, More Options

The first ask was to get more models to choose from. Everyone had their personal favorite model and so we needed to expose them. Secondly everyone had a basic set of options they wanted to tweak per each generation.

The provider made it easy to pick and choose which model we wanted to expose. For the most part they normalized fields and values too across models as well which made a single api call to the provider transferrable across models. Every now and then though, they didn't, which meant that I ultimately had to create a normalization interface layer on my side before transforming it into the request they accepted on their side. Each model we connect to was registered and defined in our system by an AIImageModel class which required translation layers between our interface to the model's underlying interface. Each implemented AIImageModel also had control on how to serialize these arguments to a POST body to pass through to the underlying provider. This allowed us to cleanly integrate a wide-range of models of varying capabilities into the Image Iterator.

## Adoption, dogfooding

This worked great. The team loved it and it really empowered their workflows. I believe the thing that made it fairly successful is how simple it is. It had incredibly utility across projects and was easy to pick up and understand. This was a good sign.

## V2 Redesign

{% include img.html page=page name="image-iterator-v2.png" %}

Shortly after V1, we got a new designer. There was much interest in modernizing the look and feel of the app. Image Iterator was ready for a visual upgrade.

What started as a plain screen with a textarea and tiles of images was replaced with what Image Iterator is today, the 5 panel view.

## Polling to Push

Initially Image Iterator ran a polling request on the in-progress image records. This is generally acceptable as images are not expected to take more the ~10 seconds to generate thus around 5 polling requests per image, but these polls start to build up as we continue to have more and more asynchronous workflows.

One solution around this is to be more strategic around when to refetch images. Short term solutions around hyper optimizing active polls are only bandaids on a fundamental issue that the front-end needs to ask for new data. The better long term solution is for the server to push that information to the front-end when ready. We had the same problem around many different aspects of the site for other types of generations, video, audio. Creating a push framework would solve more problems than just Image Iterator's

I tried to figure out what the lightest weight solution could be around push notifications. Websockets are first to come to mind but I know Django has very poor support around websocket functionality. A friend at another company used SSE's through FastAPI and I was interested in seeing how easy it would be to set up something end-to-end using this. The websocket idea was abandoned due to not needing and not wanting to support yet another interface for the front-end to communicate to the backend with. I was originally uncomfortable with the separate FastAPI SSE service approach in that it would require us to support another service which has long term implications on our deployments, monitoring, so on, but I think it was worth it in that it would solve a fairly core problem for our app across the board.

The notification service was born, a light weight redis pubsub relay that could send messages to a specific user, organization, or a global announcement. The Django web app defined a client service layer in front of the notification service to interface with the notification service. Both services share a private key that's used to encode/decode a short lived signed JWT used to authenticate against a long lived SSE connection. The notification service maintains a subscription connection for each connected user's id, org id, and the global publish stream. On page load, users would request a notification connection token, then use that token to connect a long lived SSE connection to the notification service. Additional follow-up work was done to make that SSE connection more reliable after laptop closures, or health check failures.

Once everything got hooked up, 'completion' messages were categorized and sent over the notification service for any front-end component to intercept and handle in a reuseable notification callback hook. These callbacks mostly triggered a refetch of the completed record through SWR which would load in the generated resource.

## Image Thumbnails

Images were loading into the application, but were now loading full sized images with no compression. This lead to the user downloading tens to a hundred megabytes of content on initial load. We needed a way to generate thumbnails for the images.

Instead of precreating thumbnails for all of our image resources, we lazily create thumbnails as they're called. A cache miss on the CDN for a request on an image with a given width and height would trigger an image optimizer lambda function which would generate a lower quality image optimized for that width and height. The CDN would cache that thumbnail and serve that instead of the original image. This has the benefit of our thumbnails effectively taking up no additional storage with no additional consideration around cleanup while also being specifically optimized for our current access patterns of users working in a tight scope of media at a time. The down-side here is that thumbnail would have to periodically be re-generated as the CDN cycles its cache. For as varied as our user's assets can be, I think this is the right call to only keep active project thumbnail assets in the hot cache.

## Auto titling

{% include img.html page=page name="image-iterator-titling.png" width=200 %}

With so many files being created, it soon became difficult to track which file was about what. It was too hard to distinguish which **Untitled File** was the one where you generated those cartoon rabbits. This is now pretty easily solveable with LLMs.

Taking inspiration from the OpenAI or the Claude app, sessions in those apps are shortly titled after submitting the first question. I ran a similar strategy where upon the first generation request, I triggered the auto_title task to generate a title summarizing the initial prompt as well as the image result of the initial generations as input. Multi-modal models are quite something.

## @-mentioning and references

{% include img.html page=page name="image-iterator-at-mention.png" width=400 %}

The otherside of the app had a rich catalogue of Characters and Locations that the user curated. We wanted to be able to reference those entities directly in the prompt such that the user doesn't need to upload and describe the entities themselves everytime.

I had some foresight in anticipating this use case so along with auto titling, I stuffed in auto-describing where given the first image uploaded against a Character or Location, we would run and store a short automatic description of that Character or Location. These short descriptions would be used in the background to identify characters or images in an image or reference. Image generation models generally allowed you to attach reference images to the generation prompt but there is no universal way to referencing them directly through some @-qualifier.

The best thing we could offer as a universal solution was to give our users the ability to @-mention the character or location, then in the generation endpoint, translate the mentioned references and create a mapping of the reference text to the reference description, inject that into the prompt, such that the generation model can connect the dots using the entity description mapping. This worked out surprisingly well and allowed us to side-skirt per-model solutions for a universal one.

## App integration

{% include img.html page=page name="image-iterator-button.png" width=400 %}

Having Image Iterator on its own fullscreen app worked well, but now we wanted to be able to use it for one-off generations for many different entrypoints on the rest of the site. This would be solved through creating a modal version of Image Iterator.

I anticipated this ask when I designed the front-end for V2, where given a ImageIteratorFile we can encapsulate and render the entire core chunk of Image Iterator without the chrome. Nothing else needed. This core section was planted directly in our Dialog component.

In order to make this dialog more flexible, it was wrapped in an ImageIteratorDropInButton component. This component encapsulated the logic around creating a dialog and a lookup File if none existed. It also provided callbacks for the caller to decide what to do when an image was selected. The drop-in button came with a default button, but accepted any other custom button or targetable element for maximum visual flexibility for whereever it was inserted. This button was used prolificly throughout the app.

## History Browser

{% include img.html page=page name="image-iterator-history.png" %}

Now with all these images being generated, it was becoming difficult to orient yourself on all the images you generate. We decided that a birds-eye view of your generations is a good alternative view from the standard iteration focused view.

Ultimately this is a non-trivial list view of all images generated for a file with fairly flexible grouping options. Images in this view could be grouped in arbitrary categories, by iteration, by ratings, even by prompt. Initially, I wanted the api to return images categorized in their group identity through a K:V dict where the K is grouping value and the V is the list of serialized image records. This would be possible if the overall generation records for a given file were small enough to fit on a single API page but it was hard to imagine how to paginate the complete list of records if they were keyed by their groupign value.

I realized that the grouping display we wanted to support is actually mostly a visualization problem and the rendered images list is effectively just a custom compound ordering on the image list (ratings, -created_at) or (iteration_no, -created_at). The front-end would identify when the value in the grouping key would change and place a header whenever it did so. The final schema is simply a list of the typical image records along with the specified grouping_key. The front-end read the grouping_key to identify which field and value it should track when defining the headers for each category value. In this way, we can support infinite pagination on the list while still placing header markers whenever the value on the grouping key changed.

## V3 Stable

Image Iterator become pretty stable at this point. We continued to use it in house and customers continued to enjoy it. We easily added more image generation models as they got announced.

## Video

{% include video.html page=page name="image-iterator-scrubbing.mp4" %}

One ask was to be able to generate and edit videos in Image Iterator. Our customers wanted this feature as they had an easier time to pick cinematic frames from a video than to generate one themselves.

Incorporating the video models were pretty easy, but getting the video playback to look smooth in the thumbnail was pretty interesting. I learned that videos are typically not stored with every frame on the file. They are compressed so only every few frames are saved as keyframes. The other frames in between are computed on the fly as the video plays. When scrubbing through a video, the video preview shows the closest rendered keyframe, then has to take a little bit of time to calculate the actual current frame. This amount of computation time needed to render a non-keyframe is roughly linear with how far away the previous keyframe is. Videos with less keyframes are smaller in size but produce a laggy scrubbing experience. Videos with more keyframes means there's less computation needed to render a frame and scrubbing through a video becomes smoother.

Encoding a keyframe for every frame is the solution here which enables buttery smooth video scrubbing, but its not without tradeoffs. A keyframe for every frame increases the video size so we don't want to do this for the full resolution video. I added support for video files to have a video_thumbnail concept which re-encoded the video in a much lower resolution with all keyframes rendered, this only added a few seconds onto the total generation process which resulted in a very professional, high-quality experience.

## The End

Probably one of the more prettier applications I've worked on. Its nice creating a tool that's just so immediately fun and understandable. I do believe that the focus around reducing friction and maintaining simplicity really are key when building a great consumer facing tool.
