.. _glossary globus:

Glossary
--------

.. glossary::

   Globus Collection
       A Globus Collection is a named location containing data you can access with Globus. Collections can be hosted on many different kinds of systems, including campus storage, HPC clusters, laptops, Amazon S3 buckets, Google Drive, and scientific instruments. When you use Globus, you don't need to know a physical location or details about storage. You only need a collection name. A collection allows authorized Globus users to browse and transfer files. Globus Collections can also be used for sharing data with others, for data publication, and for enabling discovery by other Globus users.


   Guest Collection
       A Guest Collection is a point of access to a storage system which is hosted on another collection, and which uses the credentials or access of the user who created it. Guest Collections are used to share data with other users.

   High Assurance
       High assurance collections are intended for protected and sensitive data. They can be created only under the High Assurance or HIPAA BAA subscription tier. Users must re-authenticate in each new application session (e.g., web browser session) and on each new device, and all data in transit is encrypted. See the Globus overview of `High Assurance collections <https://docs.globus.org/guides/overviews/high-assurance/>`__.

   Globus Connect
       Globus Connect is used to host collections. Globus Connect Server makes campus storage, such as that of an HPC cluster, accessible via Globus. Globus Connect Personal allows you to use Globus on your personal computer or laptop.

   Endpoint
       An endpoint refers to a Globus Connect Server installation, which can host one or more collections. If you use it for data transfer as a user, it is a collection: endpoints cannot be used to list or transfer files directly. Globus Connect Personal directly connects your personal computer to Globus as a mapped collection, so in that case there is no endpoint. In the past, the Globus Connect Personal client was referred to as the endpoint. Older documentation may still use this term (see the Globus overview of `collections and endpoints <https://docs.globus.org/guides/overviews/collections-and-endpoints/>`_).

   Globus
       Globus is a data sharing and data transfer platform.


.. seealso:: The official `Globus How-To pages`_.

