In addition to the provided paradigm controller behaviours, you can use the LSL framework to communicate directly with BCI Essentials python.

# Writing Markers
BCI Essentials is controlled using marker strings sent as LSL samples, which come in two broad types: [Command Markers](#command-markers) and [Event Markers](#event-markers). The `LSLMarkerWriter` component and related types are provided to streamline this process and improve clarity by explicitly defining the supported set of markers. To use it yourself, simply add the component to a unity scene and use any of the public `Push..Marker` methods using a Marker class or an explicit helper overload:
```cs
using BCIEssentials.LSLFramework;

LSLMarkerWriter OutStream = GetComponent<LSLMarkerWriter>();

OutStream.PushTrialStartedMarker();
// or
OutStream.PushCommandMarker<TrialStartedMarker>();
// or
OutStream.PushMarker(new TrialStartedMarker());

OutStream.PushMIMarker(1, 2.5f, 0);
//or
MIEventMarker marker = new(1, 3.2f, 0);
marker.WindowLength = 2.5f;
OutStream.PushMarker(marker);
```

## Command Markers
Some markers are explicit strings sent to indicate a change of state, directly controlling how data is processed.
| Content | Action |
| --- | --- |
| `Trial Started` | *no effect (trials are generally indicated by event markers)* |
| `Trial Ends` | Process and classify data from a trial if relevant to the paradigm |
| `Training Complete` | Update classifier based on training data |
| `Update Classifier` | Update classifier based on training data |

## Event Markers
The primary data driver and communication structure used by BCI Essentials are paradigm-specific markers describing discrete instances of stimulus and/or expected activity. Pushing an event marker through LSL will mark it with a timestamp, enabling the python back end to associate stimulus events and/or periods of expected behaviour with incoming data for classification.

***`Push..Marker` method arguments may not be ordered the same as markers they output.***
| Format | Example | Description |
| --- | --- | --- |
| `mi,{count},{target},{length}` | `mi,1,0,2.5` | Motor imagery training window |
| `switch,{count},{target},{length}` | `switch,1,0,2.5` | Switch access *(MI subset)* training window |
| `ssvep,{count},{target},{length},{...frequencies}` | `ssvep,4,2,1.5,12.5,18.7,24.4,30.1` | `SSVEP training or classification window |
| `tvep,{count},{target},{length},{...frequencies}` | `tvep,6,2,1.5,15.0` | TVEP training or classification window |
| `p300,s,{count},{target},{active}` | `p300,s,8,3,1` | Instance of stimulus presentation for a specific object, triggered as part of a flashing routine |
| `p300,m,{count},{target},{...active}` | `p300,m,8,3,1,3,5,7` | Instance of stimulus presentation for multiple objects simultaneously, triggered as part of a flashing routine |

### Marker Parameters
| Name | Description |
| --- | --- |
| count | Number of selectable stimlus-presenting objects |
| target | Training target for a given window or stimulus *(-1 if not relevant)* |
| length | Time length in seconds of training or classification window |
| ...frequencies | Spread list of frequencies that stimulus objects are flashing at |
| active | Index/Indices/ID(s) of objects currently presenting stimulus |
#### Object/Class Indexing
Provided marker classes and write methods are 0-indexed in regards to objects/classes, and will "translate" to the 1-indexed markers and response python back-end expects. This "translation" has to be done manually if working with raw marker strings.


# Reading Markers
Though the python back end will provide [a number of meaningful responses](#response-types), in most cases we only care about predictions from the classifier. Two levels of a stream reader class are provided at different levels of utility. In most cases, the `LSLResponseProvider` should be the most helpful. Adding this component to a Unity scene will allow you to subscribe to response callbacks by [type](#response-types), dynamically opening and polling an inlet, providing parsed responses. Incoming responses will be provided to all subscribers but are not otherwise be saved. This means that any incoming responses not relevant to any active subscriber will be discarded upon reception.
```cs
using BCIEssentials.LSLFramework;

LSLResponseProvider InStream = GetComponent<LSLResponseProvider>();

void OnPredictionReceived(LSLPredictionResponse prediction)
{
    Debug.Log($"Prediction received for object #{prediction.Value}");
}

InStream.SubscribePredictions(OnPredictionReceived);
// or
InStream.Subscribe<LSLPredictionResponse>(OnPredictionReceived);
// or
InStream.SubscribePredictions(prediction => {
    Debug.Log($"Prediction received for object #{prediction.Value}");
}
// or
InStream.SubscribeAll(response => {
    if (response is LSLPredictionResponse prediction) {
        Debug.Log($"Prediction received for object #{prediction.Value}");
    }
}
// or
InStream.Subscribe<SingleChannelLSLResponse>(response => {
    if (response is LSLPredictionResponse prediction) {
        Debug.Log($"Prediction received for object #{prediction.Value}");
    }
}

// then
InStream.UsubscribePredictions(OnPredictionReceived);
// The unsubscribe method does not need to match the subscribe helper used.
// Invalidated callbacks (from destroyed components) will be automatically unsubscribed.
// This enabled the safe use of lambdas regardless of component lifetimes,
// but they cannot be unsubscribed manually unless a reference is stored somewhere.
```
The basic `LSLStreamReader` can also be used to manually pull typed responses if desired.

## Response Types
| Type | Description |
| --- | --- |
| `LSLResponse` | Base class for all responses, *indicates parsing failure if not a more specific type* |
| `EmptyLSLResponse` | LSL sample with no content |
| `SingleChannelLSLResponse` | Base class for all expected responses, *indicates parsing failure if not a more specific type* |
| `LSLPing` | "ping" |
| `LSLPredictionResponse` | Prediction from the classifier indicating the selection of a specific object |
| `LSLMarkerReceipt` | Confirmation of receipt for a [command](#command-markers) or [event](#event-markers) marker with inherited classes for each type of marker, *indicates parsing failure if not a more specific type* |