# Frequently Asked Questions

As this wiki grows it gets harder to know where to find information, so this page is a collection of frequently asked questions.

Please add to this list! It will always be :construction: **in construction** :construction: and we really encourage everyone to update it to be more useful. If there's a question you've asked or answered more than twice then it's an FAQ and it should be in the repository.

Ideally the questions will link to an answer elsewhere in the repository to maximise the different ways of finding out more about BIDS.

* [General questions](#general-questions)
    * [What is a `json` file?](#what-is-a-json-file)
    * [What does [this word] mean?](#what-does-this-word-mean)
* [EEG specific questions](#eeg-specific-questions)
    * [How to format Hardware and Software filter fields in a .json?](#how-to-format-hardware-and-software-filter-fields-in-a-json)
    * [How to specify EEGReference and EEGGround for Biosemi referencing scheme?](#how-to-specify-eegreference-and-eegground-for-biosemi-referencing-scheme)

----------------------------------------------------------------------------------------------------------------
# General questions

### What is a `json` file?

You can find more information about `json` (and `tsv`) files in the [Metadata-file-formats](https://github.com/bids-standard/bids-starter-kit/wiki/Metadata-file-formats) page of this wiki.

### What does [this word] mean?

We're building a glossary to de-jargonise some of the terms you need to know to work with data in BIDS format. Check it out at [https://github.com/bids-standard/bids-starter-kit/wiki/Glossary](https://github.com/bids-standard/bids-starter-kit/wiki/Glossary).

# EEG specific questions

### How to format Hardware and Software filter fields in a .json?

In the modality specific sidecar file `_eeg.json`, we can specify the software and hardware filters that were applied during the collection or processing of the data. Generally, there are two accepted formats for that:

1. a string containing `"n/a"`, to show that no filter was used or the information on the filter is not available.
2. a json object containing one object per filter. This filter-specific object contains key-value pairs to describe filter parameters. As per BIDS, all frequencies SHOULD be in Hz. For example a single hardware filter could be specified as:
```json
"HardwareFilters": {"HighpassFilter": {"CutoffFrequency": 0.1}}
```

For a formatted example on how to deal with this in the BIDS context, please see this [template](https://github.com/bids-standard/bids-starter-kit/blob/master/templates/sub-01/ses-01/eeg/sub-01_ses-01_task-FilterExample_eeg.json).

### How to specify EEGReference and EEGGround for Biosemi referencing scheme?

Reference and ground electrodes for EEG data can usually be specified using the `EEGReference` and `EEGGround` fields in the modality specific sidecar file `_eeg.json`. Both fields accept a string value such as `"Placed on Cz"`.

However, some manufacturers use special referencing schemes such as the combination of a "Common Mode Sense" (CMS) and a "Driven Right Leg" (DRL) electrode. This is the case for Biosemi, as further documented on [their website](https://www.biosemi.com/faq/cms&drl.htm).

For a formatted example on how to deal with this in the BIDS context, please see this [template](https://github.com/bids-standard/bids-starter-kit/blob/master/templates/sub-01/ses-01/eeg/sub-01_ses-01_task-ReferenceExample_eeg.json).

### How to specify the micro sign in Matlab?

The symbol used to indicate µ has unicode U+00B5, which is in Matlab char(181).

