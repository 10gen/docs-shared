To use the {+csharp-driver-full+} to add a ``$out`` stage to an
aggregation pipeline, call the `Out()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.Out.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that finds movies where
the value of the ``metacritic`` field is ``100``, sorts them by title,
and writes the results to the ``top_movies`` collection:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Out.snippet.out.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/OutOutput.txt
      :language: json
      :visible: false
