To use the {+csharp-driver-full+} to add a ``$sortByCount`` stage to an
aggregation pipeline, call the `SortByCount()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.SortByCount.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that groups the incoming
``Movie`` documents by the value of their ``Rated`` field, and then
returns the number of documents in each group:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/SortByCount.snippet.sort-by-count.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/SortByCountOutput.txt
      :language: json
      :visible: false
