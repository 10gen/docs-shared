To use the {+csharp-driver-full+} to add a ``$group`` stage to an
aggregation pipeline, call the `Group()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.Group.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that groups documents by
the value of their ``Rated`` field. Each group's rating is shown in a
field named ``Rating`` in each output document. Each output document
also contains fields named ``TotalRuntime``, ``MedianRuntime``, and
``NinetiethPercentileRuntime``, which store the total, median, and 90th
percentile runtime values for movies in each group.

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Group.snippet.group.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/GroupOutput.txt
      :language: json
      :visible: false
