Each right is stored as a user metadata item prefixed by `can/`

Right name        | Options             | Description                                                             
------------------|---------------------|------------------------------------------------------------------------
`scheduler_view`  | List of channel IDs | User is privileged to view EPG-level scheduler of selected channel(s)
`scheduler_edit`  | List of channel IDs | User is privileged to edit EPG-level events of selected channel(s)
`rundown_view`    | List of channel IDs | User is privileged to view item-level rundown of selected channel(s)
`rundown_edit`    | List of channel IDs | User is privileged to edit item-level rundown
`asset_edit`      | List of folder IDs  | User is privileged to edit assets in the folders listed
`user_edit`       |                     | User is privileged to edit other users settings (except administrators)
`user_create`     |                     | User is privileged to add new users to the system (except administrators)
`job_control`     | List of action IDs  | User is privileged to execute listed actions
`service_control` | List of service IDs | User is privileged to start/stop/restart listed services
`mcr`             | List of channel IDs | User is privileged to control the channel playout |

If option is set to True (not list), user has access to all available resources. Eg. `{"can/asset_edit" : true}` means
that the user can edit every asset within the site. Site specific limitations can be applied using validation scripts.