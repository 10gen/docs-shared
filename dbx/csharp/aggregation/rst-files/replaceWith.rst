The following ``ImdbData`` class models the embedded documents
in the ``imdb`` field of each ``Movie``:

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Builders/Movie.snippet.imdb-data-class.cs
   :language: csharp
   :category: usage example

To use the {+csharp-driver-full+} to add a ``$replaceWith`` stage to an
aggregation pipeline, call the `ReplaceWith()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.ReplaceWith.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that sorts ``Movie``
documents alphabetically by title, limits the results to five documents,
and replaces each ``Movie`` document with the ``ImdbData`` document
stored in its ``Imdb`` property:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/ReplaceWith.snippet.replace-with.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/ReplaceWithOutput.txt
      :language: json
      :visible: false
