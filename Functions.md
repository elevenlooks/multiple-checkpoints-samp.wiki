#### ShowCP
>* **Parameters:**
>	* `playerid`: The id of the player to create checkpoint for
>	* `Float:x, Float:y, Float:z` - The position of the checkpoint
>* **Returns:**
>	* INVALID_CP_ID(-1) if failed to create the checkpoint
>	* The id of the checkpoint if successful
>* **Remarks:**
>	* It will print an error message if it fails to create the checkpoint(player is not connected or there's no available free map icon for that player)
 
***