This page intends to clarify some aspects of analysis with MOSCA.

## Troubleshooting

#### AttributeError: module 'lib' has no attribute 'X509_V_FLAG_CB_ISSUER_CHECK'

As indicated [here](https://stackoverflow.com/questions/73830524/attributeerror-module-lib-has-no-attribute-x509-v-flag-cb-issuer-check), run the following:
```
pip install pip --upgrade
pip install pyopenssl --upgrade
```

## FAQ

Please suggest more questions for the FAQ through an [issue](https://github.com/iquasere/MOSCA/issues) or by contacting the developer directly at jsequeira@ceb.uminho.pt