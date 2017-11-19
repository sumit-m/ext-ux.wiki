# ExtJS 6.5 User Extensions

## Topics:

Installation

Extensions:
* Login Dialog
* Register Dialog

Plugins:
* Hide Grouped Header
* MsgBus


### Login Dialog
_class: Ext.ux.form.LoginDialog_

_xtype: logindialog_

LoginDialog extends _Ext.Panel_, so any panel config options can be used. Specific to this extension are the following properties, which can be used to further configure the LoginDialog.

    language                 // object
    headerPanel              // container
    usernameField            // textfield
    passwordField            // passwordfield
    capsLockWarning          // label
    forgotPasswordAction     // button
    languageField            // combobox
    loginAction              // button
    formPanel                // formpanel

The language config object localizes all strings in the extension, and can be used to provide additional languages. The user can switch between languages using language combo selection.

The default language for the dialog can be specified by the **default** property

Language config : **en-us**

    {
        default: 'en-us',
        'en-us': {
            description: 'English - United States',
            title: 'Sign in',
            subtitle: 'or <a href=#>Create account</a>',
            status: '',
            capslockwarning: '<span class="x-fa fa-warning">&nbsp;Caps Lock is On</span>',
            waitmsg: 'Please wait...',
            field: {
                label: {
                    username: 'Username',
                    password: 'Password',
                    language: 'Language'
                },
                validation: {
                    required: {
                        username: 'Enter a username',
                        password: 'Enter a password'
                    }
                }
            },
            button: {
                text: {
                    forgotpassword: 'Forgot Password ?',
                    login: 'Login'
                }
            }
        }
    }

The other properties are standard Ext components and will accept config options for the specified components.

Usage:

    Ext.Viewport.add({
        xtype: 'logindialog',
        zIndex: 1,
        formPanel: {
            url: '/users/login'
        },
        language: {
            'it': {
                description: 'Italiano‬',
                title: 'Accedi',
                subtitle: 'o <a href=#>Crea un account</a>',
                status: '',
                capslockwarning: '<span class="x-fa fa-warning">&nbsp;Blocco maiuscole attivo</span>',
                waitmsg: 'Attendere prego...',
                field: {
                    label: {
                        username: 'Nome utente',
                        password: 'Password',
                        language: 'Lingua'
                    },
                    validation: {
                        required: {
                            username: 'Inserisci un nome utente',
                            password: 'Inserisci una password'
                        }
                    }
                },
                button: {
                    text: {
                        forgotpassword: 'Password dimenticata?',
                        login: 'Accedi'
                    }
                }
            }
        }
    });

The above example creates a LoginDialog panel, adds a Italian language config, and specifies the submit url for the formpanel.