Xatkit embeds *processors*: additional pieces of logic that can be plugged to tune the intent recognition process. *Pre-processors* operate on the user input to optimize it before intent extraction (e.g. by adding a question mark at the end of a sentence that is obviously a question). *Post-processors* are designed to operate *after* the intent recognition process, usually to set additional context parameters (e.g. perform some sentiment analysis, set whether the input is a yes/no question, etc). 

## Enable Xatkit Processors

Unless explicitly stated in the documentation, Xatkit processors can be used with *any* intent recognition engine. The bot properties file accepts the following keys to enable pre/post processors:

```properties
xatkit.recognition.preprocessors  = PreProcessor1, PreProcessor2
xatkit.recognition.postprocessors = PostProcessor1, PostProcessor2
```

The value of each property is a comma-separated list of processor names (see the table below for the list of processors embedded in Xatkit and their names). 

> 📚 You can also directly use the processor class to configure your bot programmatically: 
>
> ```java
> import static com.xatkit.core.recognition.IntentRecognitionProviderFactoryConfiguration.*;
>  
> [...]
> Configuration configuration = new BaseConfiguration();
> // Bot-specific configuration (NLP engine, database, etc)
> configuration.addProperty(RECOGNITION_PREPROCESSORS_KEY, EnglishSentimentPostProcessor.class.getSimpleName());
> ```

## Access Processor Data

Data extracted from processors is attached to the current intent and stored in the state context. `context.getIntent().getNlpData()` is a map containing all the information extracted by Xatkit processors *for the current intent*. 

The code below shows how to access the property `nlp.stanford.isYesNo` (extracted by the `IsEnglishYesNoQuestion` post-processor) and use it to tune the bot behavior:

```java
state("myState")
    .body(context -> {
        if((Boolean) context.getIntent().getNlpData().get("nlp.stanford.isYesNo")) {
            // Post a reply matching a yes/no question
        } else {
            // Post a generic reply
        }
     })
     .next()
     [...]
```


## Pre-Processors

| Name | Description | Requirements |
|-----|-----|-----|
|`SpacePunctuationPreProcessor`| Adds spaces around punctuation when needed (e.g. from "?" to " ?"). This processor is enabled by default when using the `NlpjsIntentRecognitionProvider`. | |

## Post-Processors

| Name | Description | Requirements |
|-----|-----|-----|
|`RemoveEnglishStopWords`| Removes English stop words from recognized intent's parameter values that have been extracted from `any` entities. This processor helps normalizing DialogFlow values when using `any` entities. | |
|`IsEnglishYesNoQuestion`| Sets the parameter `nlp.stanford.isYesNo` to `true` if the user input is a yes/no question, and `false` otherwise | [See Stanford CoreNLP configuration](#stanford-corenlp-configuration)|
|`EnglishSentiment` | Sets the parameter `nlp.stanford.sentiment` to a value in `["Very Negative", "Negative", "Neutral", "Positive", "Very Positive"]` corresponding to the sentiment extracted from the user input. | [See Stanford CoreNLP configuration](#stanford-corenlp-configuration) |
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
