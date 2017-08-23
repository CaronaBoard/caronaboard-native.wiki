# __nw_connection_get_connected_socket_block_invoke
Se você rodar `npm run log-ios` é provavel que tu encontre esse erro chato `Aug 23 14:49:53 LAemoroni caronaboardnative[22288] <Error>: [] __nw_connection_get_connected_socket_block_invoke 100 Connection has no connected handler`
Não tem solução até agora, você pode acompanhar a discussão [aqui](https://github.com/facebook/react-native/issues/10027).

# No Bundle URL present
![image](https://user-images.githubusercontent.com/823150/28572010-a8cd15cc-711b-11e7-9c58-746b8c168ab4.png)
How to fix: Don't close your simulator, and run again `npm run ios`(or `npm run android`)