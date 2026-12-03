To use the {+csharp-driver-full+} to add a ``$limit`` stage to an
aggregation pipeline, call the `Limit()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.Limit.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that sorts movies by
title and limits the result to the first ``5`` documents:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Limit.snippet.limit.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/LimitOutput.txt
      :language: json
