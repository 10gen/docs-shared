To use the {+csharp-driver-full+} to add a ``$sort`` stage to an
aggregation pipeline, call the `Sort()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.Sort.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that first filters for
``Movie`` documents where ``Metacritic`` equals ``100``, then sorts the
results in descending order by the ``Year`` field and ascending order by
the ``Title`` field:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Sort.snippet.sort.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/SortOutput.txt
      :language: json
      :visible: false
