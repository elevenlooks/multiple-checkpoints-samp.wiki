#### ShowCP
>* **Parameters:**
>	* `playerid`: The id of the player to create checkpoint for
>	* `Float:x, Float:y, Float:z` - The position of the checkpoint
>       * `colour` - The colour of checkpoint's mapicon(Optional)
>* **Returns:**
>	* INVALID_CP_ID(-1) if failed to create the checkpoint
>	* The id of the checkpoint if successful
>* **Remarks:**
>	* It will print an error message if it fails to create the checkpoint(playerid is invalid or there's no available free map icon for that player) 
>       * By default colour is dark red(0xAA0000FF)
 
***

#### DestroyCP
>* **Parameters:**
>	* `playerid`: The id of the player to destroy the checkpoint for
>	* `cpid` - The id of the checkpoint to destroy(Returned by ShowCP)
>* **Returns:**
>	* 0 if didn't execute successfully(Invalid checkpoint id/playerid)
>	* 1 if function executed successfully
>* **Remarks:**
>	* It will print an error message if it fails to destroy the checkpoint(cpid is invalid or player is not connected)
 
***