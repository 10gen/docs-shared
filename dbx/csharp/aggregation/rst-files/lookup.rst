The following ``Comment`` class models the documents in the
``sample_mflix.comments`` collection:

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Builders/Lookup.snippet.comment-class.cs
   :language: csharp

The following ``LookupResult`` class stores the output of the
``$lookup`` stage:

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Builders/Lookup.snippet.lookup-result-class.cs
   :language: csharp

To use the {+csharp-driver-full+} to add a ``$lookup`` stage to an
aggregation pipeline, call the `Lookup()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.Lookup.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that performs a left
outer join between the ``movies`` and ``comments`` collections. The code
joins the ``Id`` field from each ``Movie`` document to the ``MovieId``
field in the ``Comment`` documents. The comments for each movie are
stored in a field named ``Comments`` in each ``LookupResult`` document.

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Lookup.snippet.lookup.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/LookupOutput.txt
      :language: json
      :visible: false
