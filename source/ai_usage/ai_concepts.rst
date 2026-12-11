.. _ai_concepts:

AI-related concepts
===================

To help understand and discuss AI-related technology, this page describes
a few common concepts.

.. note::

   Make sure to read the :ref:`AI usage policies <ai_policies>` if you did not
   do so already!

.. _ai_usage_types:

Types of AI usage
-----------------

When referring to "using an AI tool", we mean that one is using software
that calls an AI model as part of its operation. Examples of such usage
include:

- talking to AI chatbots through e.g. a web interface
- using scientific or other applications with AI-assisted features
- using (regular) AI agents (resembling AI chatbots but with additional
  capabalities, such as :ref:`an IDE coding assistant <ai_assisted_coding>`
  reading code and proposing changes)
- launching :ref:`(near-)autonomous AI agents <agentic_ai>`

The calls to the (pretrained) AI model are commonly referred to as
"AI (model) inference". Various types of AI models exist, ranging from:

- computer vision models (image classification, feature detection, ...)
- speech synthesis models
- large language models (LLMs)
- vision-language models (VLMs)
- ...

AI models that are capable of *producing* content (as opposed to e.g. mere
classification) are referred to as "generative AI".

Another useful distinction is where the AI model is hosted (i.e. who controls
the servers that are used for applying the model). In the common "off-premise"
case this is a (often commercial) provider such as Google, Meta or Microsoft.
In the "on-premise" case, the AI model is run on hardware owned by you or your
institution. Note that all advanced 'frontier' models require significant GPU
memory and compute power and are therefore neither cheap nor easy to deploy
locally.

.. _ai_assisted_coding:

AI-assisted coding
------------------

AI coding assistants are AI agents that help with software development
such as writing, debugging and optimizing code. These tools can either be
CLI based or be used via interactive development environments (IDEs)
such as Eclipse, PyCharm or Visual Studio Code. Common examples include
Claude Code, Github Copilot and OpenAI Codex.

.. _agent_harness:

Agent harness
-------------

When using AI agents, such as AI coding assistants, the end user is normally
not interacting directly with the chosen (LLM) AI model. A so-called agent
'harness' acts as an intermediary, for different reasons. One is to
provide more context to the model (not just the user's last prompt). Also
various security requirements are typically verified by the agent harness,
for example ensuring that no disallowed shell commands are proposed and asking
for permission before making changes. A harness may also offer a "sandbox"
mode in which commands are executed in an isolated environment, which is also
recommened. To be able to comply with :ref:`applicable AI policies
<ai_policies>`, you must therefore verify how your agent harnesses are
configured and make modifications where necessary.

.. _agentic_ai:

Agentic AI
----------

Agentic AI is a paradigm where AI agents operate (nearly) autonomously to
perform tasks. :ref:`Its use on VSC infrastructure is strictly forbidden.
<ai_human_in_the_loop>`
