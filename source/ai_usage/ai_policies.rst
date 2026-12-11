.. _ai_policies:

#################
AI usage policies
#################

While it is possible to use artificial intelligence (AI) tools on VSC
infrastructure (compute, data, cloud), be aware that all AI usage must comply
with different types of policies:

1. The IT and AI policies of the institute or company you are working for.

2. The IT and AI policies of the VSC site hosting the infrastructure
   where you intend to use the AI tools or give the AI tool access to:

.. tab-set::
   :sync-group: vsc-sites

   .. tab-item:: KU Leuven/UHasselt
      :sync: kuluh

      * `KU Leuven GenAI policy`_
      * `Using ICT resources at KU Leuven <https://www.kuleuven.be/english/ictresources>`__

   .. tab-item:: UAntwerpen
      :sync: ua

      TBD

   .. tab-item:: UGent
      :sync: ug

      TBD

   .. tab-item:: VUB
      :sync: vub

      TBD

3. All VSC policies that apply to you as a user (such as not overloading
   login nodes, networks and filesystems, and thinking twice before submitting
   large scale calculations).

4. Any other relevant policies such as the
   `EU AI Act <https://www.euaiact.com/>`__.

If you are for example affiliated with UGent and want to use AI tools on a
VSC cluster hosted at VUB, you need to adhere to the IT and AI policies of both
UGent and VUB. In case different policies apply to a given situation or action,
it is therefore the most restrictive policy that needs to be followed.
The VSC admins reserve the right to withhold user access and terminate user
processes in case of non-compliance.

The next sections describe in more detail how a number of the most important
policies apply to VSC users. Note that these are only reminders and do not
substitute a careful reading of the policies themselves.

.. _ai_accountability:

Accountability
==============

You remain responsible for all actions performed under your VSC account,
including those performed or recommended by AI tools. This notion of
accountability is common to the AI policies of all VSC sites and therefore
applies to all VSC users.

.. _ai_data_protection:

Data protection
===============

All VSC users (through the IT and AI policies of the different VSC sites)
are required to correctly handle sensitive or confidential information,
such as non-anonymized patient data, financial records, patented designs,
passwords, access tokens and the like.

This requirement is particularly relevant in the context of AI tools, which
often involve sending data to a third party (e.g. the company's servers
hosting the AI model). Any data read by the AI tool can only be expected to
remain protected when using AI tools for which your subscription includes a
data protection agreement or if you are hosting the AI model yourself.
Free subscriptions almost certainly imply that processed data may be leaked,
sold and/or incorporated in future AI models. Be sure to carefully evaluate
the terms of conditions of any AI tools with respect to data handling.

Finally, also note that (even in the presence of a data protection agreement)
an AI tool may still suggest certain actions which can lead to data exposure.
An AI coding assistant may for example propose to ask a certain question to
a web search engine and that question may itself contain confidential
information. Such suggestions must therefore not be approved, which means
that also data protection requires :ref:`staying in the loop
<ai_human_in_the_loop>`.


.. _ai_human_in_the_loop:

Human in the loop
=================

All VSC users (through the IT and AI policies of the different VSC sites)
need to ensure that they (a human) remains in the loop when using AI tools.
You must therefore

- not let (near-)autonomous AI agents (also known as "agentic AI") access
  or use VSC infrastructure,
- not let regular AI agents (such as coding assistants) work on VSC
  infrastructure in 'YOLO' or other overly permissive modes.

We strongly recommend to review every command that the AI agent proposes to
execute and to configure your AI tool and/or IDE such that you are indeed
asked for review. Pay special attention to any commands that may remove data,
leak data, or generate excessive load (such as using too much resources on
the login nodes or traversing large collections of data). Also keep in mind
that ``SKILL.md`` and ``AGENTS.md`` files are only advisory and so will not
allow you to enforce being kept in the loop.

.. _ai_tool_integrity:

Tool and model integrity
========================

Likewise, all VSC users must be aware that AI tools and models, like all
software, can potentially be compromised. Only use tools and models from
trusted sources, while keeping in mind that:

- also models from platforms such as `huggingface`_ and `ollama`_ should
  not be trusted by default (example: a malicious entity publishes a finetuned
  model that enables AI poisoning attacks),

- also all ``SKILL.md`` and ``AGENTS.md`` files (and other ones like it)
  need to be carefully reviewed, as these may also be poisoned,

- it is necessary to stay up-to-date with respect to the latest security
  advisories and patches related to the AI models and tools that you use.

