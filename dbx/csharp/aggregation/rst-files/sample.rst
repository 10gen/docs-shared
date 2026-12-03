To use the {+csharp-driver-full+} to add a ``$sample`` stage to an
aggregation pipeline, call the `Sample()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.Sample.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that returns five random
documents from the input collection:

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Builders/Sample.snippet.sample.cs
   :language: csharp
   :copyable: true
   :category: usage example
