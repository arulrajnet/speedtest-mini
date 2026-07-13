Speedtest Mini
--------------

Build your own speedtest server with docker.


```
docker run -p 58080:80 -d --name speedtest -t arulrajnet/speedtest-mini:latest
```

Use [speedtest-cli](https://github.com/sivel/speedtest-cli) to test your server:

```
speedtest-cli --mini http://<your-server-ip>:58080/
```

## Author

<p align="center">
  <a href="https://x.com/arulrajnet">
    <img src="https://github.com/arulrajnet.png?size=100" alt="Arulraj V" width="100" height="100" style="border-radius: 50%;" class="avatar-user">
  </a>
  <br>
  <strong>Arul</strong>
  <br>
  <a href="https://x.com/arulrajnet">
    <img src="https://img.shields.io/badge/Follow-%40arulrajnet-1DA1F2?style=for-the-badge&logo=x&logoColor=white" alt="Follow @arulrajnet on X">
  </a>
  <a href="https://github.com/arulrajnet">
    <img src="https://img.shields.io/badge/GitHub-arulrajnet-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub @arulrajnet">
  </a>
  <a href="https://linkedin.com/in/arulrajnet">
    <img src="https://custom-icon-badges.demolab.com/badge/LinkedIn-arulrajnet-0A66C2?style=for-the-badge&logo=linkedin-white&logoColor=white" alt="LinkedIn @arulrajnet">
  </a>
</p>

[twitterhandle]: https://twitter.com/arulrajnet "Follow @arulrajnet on Twitter"
[avatar]: https://avatars0.githubusercontent.com/u/834529?s=70
[unixmen_ref]: http://www.unixmen.com/install-speedtest-net-server-centos-7/ "Install speedtest in CentOS 7"
[screenshot.png]: https://raw.githubusercontent.com/arulrajnet/speedtest-mini/master/screenshot.png "screenshot of speedtest mini"
