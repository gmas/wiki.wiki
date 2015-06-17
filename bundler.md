#### nokogiri 1.6.0 xml2 pointing at system libxml2  
`bundle exec gem uninstall nokogiri`  

```bash
bundle config build.nokogiri \  
  --with-xml2-include=/usr/include/libxml2/libxml \  
  --with-xml2-lib=/usr/lib \  
  --with-xslt-include=/usr/include/libxslt \  
  --with-xslt-lib=/usr/lib
#or add to .bundle/config
BUNDLE_BUILD__LIBXML-RUBY: --with-xml2-lib=/usr/lib --with-xml2-include=/usr/include/libxm│
l2  --with-xslt-dir=/usr/include/libexslt                                                 │
BUNDLE_BUILD__NOKOGIRI: --with-xml2-lib=/usr/lib --with-xml2-include=/usr/include/libxml2 │
--with-xslt-dir=/usr/include/libexslt 
```

```bash
# might need to set this NOKOGIRI_USE_SYSTEM_LIBRARIES=1 
bundle install  
```
 

#### update single gem
```bash
bundle update --source GEM_NAME
```