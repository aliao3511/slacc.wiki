
* `/` : splash page
* `Root`
    * `App`
        * `Nav Bar`
            * `/sign_up` : `SessionForm` (if signed out)
            * `/sign_in` : `SessionForm` (if signed out)
            * logout button
        * `Side Bar`
            * `Channel Links`
            * `Direct Messages Links`
        * `Main`
            * `/workspace/:id` : `Workspace` 
                * `/workspace/:id/channel/:id` : `Channel`
                    * `/messages/:id` : `Messages`
            * `/workspace/:id/channel/:id` : `Direct Messages` (also channel)
                * `/messages/:id` : `Messages`
            * `MessageForm`