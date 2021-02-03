Xatkit embeds *processors*, that are additional pieces of logic that can be plugged to tune the intent recognition process. Pre-processors operate on the user input to optimize it before intent extraction (e.g. by adding a question mark at the end of a sentence that is obviously a question). On the other hand, post-processors are designed to operate *after* the intent recognition process, usually to set additional context parameters (e.g. perform some sentiment analysis, set whether the input is a yes/no question, etc). 

Unless explicitly stated in the documentation, Xatkit processors can be used with *any* intent recognition engine. To integrate Xatkit processors in your bot you need to add the following lines in your bot configuration:

```properties
xatkit.recognition.preprocessors  = PreProcessor1, PreProcessor2
xatkit.recognition.postprocessors = PostProcessor1, PostProcessor2
```

Processors are set using their name (see the table below for the list of processors embedded in Xatkit). Note that each property accepts a list of comma-separated processor names.



> 📚 You can also directly use the processor class to configure your bot programmatically: 
>
> ```java
> import static com.xatkit.core.recognition.IntentRecognitionProviderFactoryConfiguration.*;
>  
> [...]
> 
> configuration.addProperty(RECOGNITION_PREPROCESSORS_KEY, EnglishSentimentPostProcessor.class.getSimpleName());
> ```



## Pre-Processors

| Name | Description | Requirements |
|-----|-----|-----|
|`SpacePunctuationPreProcessor`| Adds spaces around punctuation when needed (e.g. from "?" to " ?"). This processor is enabled by default when using the `NlpjsIntentRecognitionProvider`. | |

## Post-Processors

| Name | Description | Requirements |
|-----|-----|-----|
|`RemoveEnglishStopWords`| Removes English stop words from recognized intent's parameter values that have been extracted from `any` entities. This processor helps normalizing DialogFlow values when using `any` entities. | |
|`IsEnglishYesNoQuestion`| Sets the context parameter `nlp.isYesNo` to `true` if the user input is a yes/no question, and `false` otherwise | [See Stanford CoreNLP configuration](#stanford-corenlp-configuration)|
|`EnglishSentiment` | Sets the context parameter `nlp.sentiment` to a value in `["Very Negative", "Negative", "Neutral", "Positive", "Very Positive"]` corresponding to the sentiment extracted from the user input. | [See Stanford CoreNLP configuration](#stanford-corenlp-configuration) |
| `TrimParameterValuesPostProcessor` | Removes leading/trailing spaces in extracted parameter values (e.g. from "Barcelona " to "Barcelona"). This processor is enabled by default when using the `NlpjsIntentRecognitionProvider`. | |
| `TrimPunctuationPostProcessor` | Removes punctuation in extracted parameter values (e.g. from "Barcelona!" to "Barcelona"). This processor is enabled by default when using the `NlpjsIntentRecognitionProvider`. | |

## Stanford CoreNLP Configuration

Stanford CoreNLP is not embedded by default in Xatkit. Add the following dependencies in your bot's `pom.xml` if you want to use a Stanford CoreNLP processor:
```xml
<dependency>
    <groupId>edu.stanford.nlp</groupId>
    <artifactId>stanford-corenlp</artifactId>
    <version>3.9.2</version>
    <exclusions>
        <exclusion>
            <groupId>com.google.protobuf</groupId>
            <artifactId>protobuf-java</artifactId>
        </exclusion>
    </exclusions>
</dependency>

<dependency>
    <groupId>edu.stanford.nlp</groupId>
    <artifactId>stanford-corenlp</artifactId>
    <version>3.9.2</version>
    <classifier>models</classifier>
    <exclusions>
        <exclusion>
            <groupId>com.google.protobuf</groupId>
            <artifactId>protobuf-java</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

> 📚 You can use models for specific language by adapting the classifier. For example `<classifier>models-chinese</classifier>` imports the chinese models.
