```java
package com.sicent.net008client.web.decorator.function;

 

import java.net.URLDecoder;

import java.util.ArrayList;

import java.util.List;

import java.util.Map;

 

import org.apache.commons.lang.StringUtils;

 

import com.giants.decorator.core.Parameter;

import com.giants.decorator.core.exception.TemplateException;

import com.giants.decorator.core.function.FunctionHandler;

import com.sicent.net008client.common.Net008ClientHelper;

import com.sicent.net008client.version.control.InternetBar;

import com.sicent.net008client.version.control.Module;

import com.sicent.net008client.version.control.VersionWrapper;

import com.sicent.net008client.version.service.VersionService;

 

public class GetModuleConfigFunctionHandler implements FunctionHandler {

 

    @Override

    public Object execute(Map<String, Object> globalVarMap, Object dataObj,

            List<Parameter> parameters) throws TemplateException {

        try {

            String snbid = (String) parameters.get(0).parse(globalVarMap,dataObj);

            String vendorType = (String) parameters.get(1).parse(globalVarMap,dataObj);

            if (StringUtils.isEmpty(snbid) || StringUtils.isEmpty(vendorType)) {

                return new ArrayList<Module>();

            }

            VersionService versionService = (VersionService) Net008ClientHelper.getSpringBean("versionService");

            snbid = URLDecoder.decode(snbid, "UTF-8");

            InternetBar internetBar = versionService.findInternetBar(snbid, vendorType);

            VersionWrapper versionWrapper = versionService.findVersion(internetBar);

            return versionWrapper.getModules();

        } catch (Exception e) {

            return new ArrayList<Module>(); 

        }

    }

}
```

sdfsfsdf