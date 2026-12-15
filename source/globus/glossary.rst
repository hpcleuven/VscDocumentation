.. _glossary globus:

Glossary
--------

.. glossary::

   Globus Collection
       A Globus Collection is a named location containing data you can access with Globus. Collections can be hosted on many different kinds of systems, including campus storage, HPC clusters, laptops, Amazon S3 buckets, Google Drive, and scientific instruments. When you use Globus, you don't need to know a physical location or details about storage. You only need a collection name. A collection allows authorized Globus users to browse and transfer files. Globus Collections can also be used for sharing data with others, for data publication, and for enabling discovery by other Globus users.


   Guest Collection
       A Guest Collection provides access to data on a storage system for the purpose of sharing it with other users. Globus accesses the storage system on behalf of the user who created the Guest Collection. The creator can grant other users permission to access the shared data without those users needing their own account on the storage system.

   High Assurance Collection
       High assurance collections are intended for protected and sensitive data. They can be created only under the High Assurance or HIPAA BAA subscription tier. Users must re-authenticate in each new application session (e.g., web browser session) and on each new device, and all data in transit is encrypted. See the Globus overview of `High Assurance collections <https://docs.globus.org/guides/overviews/high-assurance/>`__.

   Globus Connect
       Globus Connect is used to host collections. Globus Connect *Server* makes campus storage, such as that of an HPC cluster, accessible via Globus. Globus Connect *Personal* allows you to use Globus on your personal computer or laptop.

   Endpoint
       An endpoint refers to a Globus Connect Server installation, which can host one or more collections. A collection provides access to data and is what users interact with to browse and transfer files. Endpoints themselves do not provide direct access to files. Globus Connect Personal directly connects your personal computer to Globus as a mapped collection, so in that case there is no endpoint.

   Globus
       Globus is a data sharing and data transfer platform.


.. seealso:: The official `Globus How-To pages`_.

