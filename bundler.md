### nokogiri 1.6.0 xml2 pointing at own libxml2  
`bundle exec gem uninstall nokogiri`  
```
bundle config build.nokogiri \  
  --with-xml2-include=/usr/include/libxml2/libxml \  
  --with-xml2-lib=/usr/lib \  
  --with-xslt-include=/usr/include/libxslt \  
  --with-xslt-lib=/usr/lib
```

`NOKOGIRI_USE_SYSTEM_LIBRARIES=1 bundle install`  