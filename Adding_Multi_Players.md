# Problem statement:
 To create a page to add multiple players from local files consisting of new player's data.

# Events required:
* onSearchFileFromLocal()
* onSelectFileFromLocal()
* onUpload()
* onMappingInputValue()
* onSubmit()

***

# onSearchFileFromLocal():
> This event will be triggered when the browse file button is selected from the player's page

## Possibilities:
* triggeredWithoutNetwork()
* cancelledWithoutSelectingAnyFile()
* desiredFileIsFound()
* desiredFileIsNotFound()

### Jobs to be done:
1. Open the user's local machine directory.


***

# onSelectFileFromLocal():
> This event will be triggered once a file is been selected from the local directory (proceeded from onSearchFileFromLocal())
> Supported file extensions: .xlxs, .xls, .cvv 

## Possiblities:
* selectedFileWithUnsupportedFormat()
### Jobs to be done:
      1. error with message "file is unsupported" must be displayed in the player's page

***

* selectedFileWithSupportedFormat()
### Jobs to be done:
      1. The path of the file must be set in the file-path-input
      2. The data in the file must be in the player input-fields(can be random)


***
