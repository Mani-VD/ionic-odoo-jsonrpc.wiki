* Ionic app's angular module for working with odoo ERP.
* Dependencies:ionic-native-HTTP module.
* Download odoo_ionic_jsonrpc folder to your project's src folder. Import it as npm module inside your component and use its features.
* Add it to app.module.ts.
![Odoo Logo](https://www.odoo.com/web/image/website/1/social_default_image?unique=52b5497) +![Ionic Logo](https://cdn-images-1.medium.com/max/1000/1*ZU1eWct801yP-QpUJOaI6Q.png)

import { OdooRPCService } from '../manikandan_odoo_ionic_jsonrpc';
...
constructor(private odoo:OdooRPCService){}


commonly used methods
login(db,username,password)
searchRead(model_name,domain,fields,limit,offset,context)
call(model_name,method_name,args,kw_args)