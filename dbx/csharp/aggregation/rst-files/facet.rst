To use the {+csharp-driver-full+} to add a ``$facet`` stage to an
aggregation pipeline, call the `Facet()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.Facet.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that executes two
parallel aggregations. The first aggregation distributes incoming
documents into five groups by the value of their ``Runtime`` field. The
second aggregation counts each value in the ``Rated`` field and returns
the count for each value, limited to the top five values.

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Facet.snippet.facet.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/FacetOutput.txt
      :language: json
      :visible: false
