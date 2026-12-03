To use the {+csharp-driver-full+} to add a ``$count`` stage to an
aggregation pipeline, call the `Count()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.Count.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that returns a count of
all documents in the ``movies`` collection where the ``metacritic``
field has the value ``100``:

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Builders/Count.snippet.count.cs
   :language: csharp
   :copyable: true
   :category: usage example
