# The Real World Is Not a Dropdown Menu: Why Fixed-Label Vision Models Break Down

## A Simple Assumption With Big Limits

Computer vision has seen tremendous progress in the last decade. Vision models can classify images, detect objects, produce pixel-level segmentations, analyze medical imagery, discover defects, and retrieve visual data from huge repositories. In the right constrained domain, today’s systems can provide very strong results.

But many computer vision models have a simple underlying assumption: they are classifying visual data into a fixed set of output labels.

Such a paradigm makes sense for a constrained vision task. A model trained on digits only has to distinguish between ten possible digits. Similarly, a model trained on cats, dogs, cars, and airplanes only has to choose between those four categories. However, this approach fails to capture many real-world use cases, where the model has to reason about an open world of concepts.

Some of the ways visual recognition systems fail in the real world include:

- Understanding or describing objects that the model has not seen before.
- Describing rare or anomalous phenomena.
- Matching a visual observation against a description, such as “the image shows X.”
- Answering unusual questions that the model was not trained on.

## The Fixed-Label Era

Computer vision systems are often built on the following setup: acquire and curate a labeled dataset, train a vision model to recognize visual observations as belonging to a fixed set of labels, and use that model to perform classification.

Two major types of models used for these computer vision systems are Convolutional Neural Networks, or CNNs, and Vision Transformers, or ViTs. Both can be used for vision classification tasks, with CNNs learning hierarchical patterns in images through convolution filter operations and ViTs dividing images into patches before analyzing context with self-attention.

**Image → CNN / ViT → fixed class label prediction**

_A traditional CNN classifier extracts visual features from an image, passes them through a classifier, and outputs probabilities over a fixed set of classes. Source: adapted from IONOS Digital Guide._

The major limitation of these vision systems is not necessarily the architecture itself. 

It is the fixed set of output labels. While CNNs and ViTs can learn rich visual patterns, many supervised classification systems are still constrained to differentiate between a fixed set of classes.

## Where Fixed Labels Fail

A fixed set of output labels works well for narrow domains. 

The real world, however, is filled with use cases that go beyond distinguishing between a handful of classes.

The real world often contains new objects, rare corner cases, and anomalous observations that are not found in the training set. It also contains questions and descriptions that a vision system was not explicitly trained to answer. For example, a robot may need to follow an instruction like “pick up the red cup next to the laptop,” which requires reasoning about objects, attributes, and spatial relationships rather than choosing from a single fixed category.

A real-world manufacturing system might require a vision system to analyze defects. A binary “good” or “bad” label is not sufficient to describe the defect, its nature, or its likely cause.

## What Real-World Vision Systems Need

Real-world vision systems need to perform open-ended reasoning to answer questions such as: What is happening here? What is a valid description of what I am seeing? What changed from the last image to this image? Does this image depict X or not? Does this image contain evidence for claim X?

This requires systems that move from a closed set of possible answers, such as class labels, to more open-ended answers that are grounded in what the image shows.

Traditional image classification tasks have a fixed set of answers. Newer tasks move toward more open-ended outputs, such as captions, descriptions, retrieval results, or natural language answers. Such a shift represents a change from interfaces where the user asks “what is this image?” and the system answers with a label, to interfaces where the user asks “does this image depict X?” and the system answers using natural language.

A different approach to the problem involves zero-shot or few-shot methods. Such approaches attempt to allow the model to reason about concepts not present in the training set by using broader sources of supervision, such as natural language, or by adapting from a small number of examples.

## Zero-Shot Image Classification Using Natural Language Supervision

Zero-shot image classification using natural language supervision is one approach to this traditional label problem. 

CLIP, or Contrastive Language-Image Pre-training, uses a large-scale dataset of 400 million image-text pairs collected from the internet. The model uses an image encoder and a text encoder, both projecting their outputs into a shared embedding space (Radford et al., 2021).

_CLIP learns a shared embedding space for images and text by contrastively training image and text encoders to align matching pairs and separate mismatched pairs. Source: OpenAI._

During training, for every batch of image-text pairs, the model compares image and text embeddings using cosine similarity. It learns to bring the embeddings of correct image-text pairs closer together while pushing apart the embeddings of incorrect image-text pairs (Radford et al., 2021). Essentially, the model learns associations between visual concepts and language without being explicitly trained for one specific computer vision task.

One of the interesting properties of CLIP is that it can perform zero-shot classification. Given an image, the model can compare natural language prompt options and select the one that is the best match. In practice, this means one can use prompts such as “a photo of a cat” or “a photo of a dog” as candidate descriptions and select the one with the highest cosine similarity to the image embedding.

_Zero-shot learning allows a model to classify an unseen category by using semantic information, such as attributes or natural language descriptions, rather than relying only on examples of that exact class. Source: ModulAI._

This approach does not require hard-coding a set of classes into the model. Instead, class labels can be provided as natural language prompts to the text encoder.

It is important to note that the usefulness of such approaches is highly contextual and depends on the exact task, prompt design, and distance of test examples from the training distribution. Nevertheless, such methods provide a valuable shift from fixed output classes toward reasoning about natural language descriptions.

## From CLIP to Modern VLMs

While CLIP is a powerful tool for zero-shot image classification and image-text retrieval, it is not a fully fledged vision-language assistant. Given an image, CLIP does not directly generate free-form natural language captions or answers. Modern vision-language models, or VLMs, go beyond this limitation by operating on both vision and language modalities at once.

One approach, used by LLaVA (Liu et al., 2023), is to connect a vision encoder with a large language model using a projection layer. The vision encoder generates embeddings of the input image, and the projection layer, usually a single linear layer or sometimes a small neural network, maps these embeddings into a space the language model can process alongside text tokens. Another approach, used by Flamingo (Alayrac et al., 2022), connects vision and language through cross-attention layers. The general idea behind these models is to allow the language model to use visual information while performing downstream tasks such as captioning, visual question answering, and multimodal dialogue.

Such models operate with a different interface. Rather than only retrieving existing captions or matching an image to candidate prompts, they can generate natural language responses given an image input.

Specifically, a traditional CNN-based image classifier works as follows: image in, class label out. A CLIP-based zero-shot classifier works as follows: image plus a list of potential prompts in, best matching prompt out. 

A modern vision-language model works as follows: image and prompt in, natural language response out.

This is much closer to how humans operate. Rather than only classifying images into existing categories, we interpret what an image might mean. These vision-language models are more expressive than traditional fixed-label classifiers and can be used for a variety of tasks, from captioning to complex visual dialogues.

## Where Do We Go from Here?

Fixed-label vision systems are unlikely to disappear. For narrow use cases, a carefully designed CNN or ViT can provide excellent results with minimal resources. However, for many open-ended real-world use cases, such approaches are insufficient.

Human oversight is also likely to remain important, especially in cases where a vision system needs to make a judgment call about ambiguous evidence. Future research will also likely involve finding better ways to ground vision systems in reality, ensuring that captions, labels, or answers generated by vision systems actually correspond to what is present in the image.

Fixed-label systems have allowed computer vision to achieve excellent results in narrow domains. However, the real world is rarely confined to a small set of categories. Zero-shot approaches using natural language supervision, along with modern vision-language models, allow us to think about new ways of interacting with vision systems beyond choosing between a few fixed options.
