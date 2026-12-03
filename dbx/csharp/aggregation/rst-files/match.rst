To use the {+csharp-driver-full+} to add a ``$match`` stage to an
aggregation pipeline, call the `Match()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.Match.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that matches all
``Movie`` documents where the ``Title`` field is equal to ``"The
Godfather"``:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/Match.snippet.match.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/MatchOutput.txt
      :language: json
