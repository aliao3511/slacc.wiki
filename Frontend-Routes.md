
* `Root`
    * `App`
        * `/sign_up` if signed out
        * `/sign_in` if signed out
        * `/workspace/:id` : `Workspace`
            * `/workspace/:id/channel/:id` : `Channel`
                * `/messages/:id` : `Messages`
            * ``/workspace/:id/channel/:id` : `Direct Messages` (also channel)
                * `/messages/:id` : `Messages`
* `/` : splash page
* `/sign_up` : `SessionForm`
* `/sign_in` : `SessionForm`
* 