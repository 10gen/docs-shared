The following ``WeatherMeasurement`` class represents documents in a
collection of weather measurements:

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Builders/SetWindowFields.snippet.weather-measurement-class.cs
   :language: csharp

To use the {+csharp-driver-full+} to add a ``$setWindowFields`` stage to
an aggregation pipeline, call the `SetWindowFields()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.SetWindowFields.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that uses the
``Rainfall`` and ``Temperature`` fields to compute the accumulated
rainfall, moving average temperature, median temperature, and 90th
percentile rainfall over the past month for each locality:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/SetWindowFields.snippet.set-window-fields.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/SetWindowFieldsOutput.txt
      :language: json
      :visible: false
