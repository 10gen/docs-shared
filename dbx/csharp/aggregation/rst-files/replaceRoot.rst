The following ``ImdbData`` class models the embedded
``imdb`` document:

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Builders/Movie.snippet.imdb-data-class.cs
   :language: csharp

To use the {+csharp-driver-full+} to add a ``$replaceRoot`` stage to an
aggregation pipeline, call the `ReplaceRoot()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.ReplaceRoot.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that filters for
``Movie`` documents that have an ``imdb`` field, sorts them by title,
limits the result to five documents, and replaces each document with its
embedded ``ImdbData`` document:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/ReplaceRoot.snippet.replace-root.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/ReplaceRootOutput.txt
      :language: json
      :visible: false
