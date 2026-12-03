To use the {+csharp-driver-full+} to add a ``$unionWith`` stage to an
aggregation pipeline, call the `UnionWith()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.UnionWith.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that combines movies with
a ``Metacritic`` score of ``100`` from the ``sample_mflix.movies``
collection with movies matching the same criteria:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/UnionWith.snippet.union-with.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/UnionWithOutput.txt
      :language: json
